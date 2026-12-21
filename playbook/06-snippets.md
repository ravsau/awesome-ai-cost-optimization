# Patterns and Snippets

[Playbook](00-start-here.md) · Previous: [Audit Checklist](05-audit-checklist.md)

Concrete, copy-pasteable techniques. Each snippet is the smallest thing that moves cost meaningfully.

## Anthropic prompt caching

Reads are billed at 10% of input price. ~90% savings on repeated long system prompts. (Writes cost 1.25–2× input — confirm reads are landing.)

```python
import anthropic
client = anthropic.Anthropic()

LARGE_SYSTEM_PROMPT = open("docs/handbook.md").read()  # e.g. 50k tokens

resp = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=512,
    system=[
        {
            "type": "text",
            "text": LARGE_SYSTEM_PROMPT,
            "cache_control": {"type": "ephemeral"},  # the cache breakpoint
        }
    ],
    messages=[{"role": "user", "content": "Summarize section 3."}],
)
print(resp.usage)  # cache_read_input_tokens > 0 on the second call
```

## OpenAI Batch API submission

50% discount on async (up to 24h) batch jobs.

```python
import json
from openai import OpenAI
client = OpenAI()

with open("batch.jsonl", "w") as f:
    for i, prompt in enumerate(prompts):
        f.write(json.dumps({
            "custom_id": f"req-{i}",
            "method": "POST",
            "url": "/v1/chat/completions",
            "body": {"model": "gpt-4o-mini",
                     "messages": [{"role": "user", "content": prompt}]}
        }) + "\n")

upload = client.files.create(file=open("batch.jsonl", "rb"), purpose="batch")
batch = client.batches.create(
    input_file_id=upload.id,
    endpoint="/v1/chat/completions",
    completion_window="24h",
)
print(batch.id, batch.status)
```

## LiteLLM fallback ladder

Cheap model first, escalate on failure. Typical mix: 80% on Haiku, ~15% on Sonnet, ~5% on Opus.

```python
from litellm import Router

router = Router(
    model_list=[
        {"model_name": "tier-cheap",
         "litellm_params": {"model": "anthropic/claude-haiku-4-5"}},
        {"model_name": "tier-mid",
         "litellm_params": {"model": "anthropic/claude-sonnet-4-6"}},
        {"model_name": "tier-strong",
         "litellm_params": {"model": "anthropic/claude-opus-4-7"}},
    ],
    fallbacks=[{"tier-cheap": ["tier-mid", "tier-strong"]}],
    num_retries=1,
)

resp = router.completion(
    model="tier-cheap",
    messages=[{"role": "user", "content": "Classify: ..."}],
)
```

## Redis-backed semantic cache

Near-duplicate questions stop costing money. Effective when input-embedding cost is small vs the completion you'd otherwise pay for.

```python
import redis, numpy as np
from openai import OpenAI
oai, r = OpenAI(), redis.Redis(decode_responses=False)

def embed(text):
    return np.array(oai.embeddings.create(
        model="text-embedding-3-small", input=text, dimensions=256
    ).data[0].embedding, dtype=np.float32)

def cached_completion(prompt, threshold=0.93):
    q = embed(prompt)
    for key in r.scan_iter(b"cache:*"):
        v = np.frombuffer(r.hget(key, b"vec"), dtype=np.float32)
        sim = float(q @ v) / (np.linalg.norm(q) * np.linalg.norm(v))
        if sim > threshold:
            return r.hget(key, b"answer").decode()
    ans = oai.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
    ).choices[0].message.content
    r.hset(f"cache:{hash(prompt)}",
           mapping={b"vec": q.tobytes(), b"answer": ans.encode()})
    return ans
```

## LLMLingua compression

Up to 20x fewer input tokens before calling the expensive model.

```python
from llmlingua import PromptCompressor
from openai import OpenAI

compressor = PromptCompressor(
    model_name="microsoft/llmlingua-2-xlm-roberta-large-meetingbank",
    use_llmlingua2=True,
)
long_context = open("call_transcript.txt").read()
out = compressor.compress_prompt(
    long_context, rate=0.33, force_tokens=["\n", "?", "."]
)
print("saved tokens:", out["origin_tokens"] - out["compressed_tokens"])

resp = OpenAI().chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user",
               "content": f"{out['compressed_prompt']}\n\nSummarize."}],
)
```

## Cost-guard wrapper

Estimate $ before the call; reject if it'd blow the budget. Stops runaway agent loops.

```python
from tokencost import calculate_prompt_cost, calculate_completion_cost
from openai import OpenAI

MAX_USD_PER_CALL = 0.05
client = OpenAI()

def safe_chat(messages, model="gpt-4o", max_tokens=1024):
    in_cost = calculate_prompt_cost(messages, model)
    est_out_cost = calculate_completion_cost("x " * max_tokens, model)
    total = float(in_cost + est_out_cost)
    if total > MAX_USD_PER_CALL:
        raise RuntimeError(f"Budget exceeded: ${total:.4f} > ${MAX_USD_PER_CALL}")
    return client.chat.completions.create(
        model=model, messages=messages, max_tokens=max_tokens,
    )
```

## Loop detector

Catches an infinite agent loop on iteration two instead of day eleven.

```python
import hashlib

seen = set()

def guard_step(tool_name, payload, max_steps=25):
    h = hashlib.sha256(f"{tool_name}:{payload}".encode()).hexdigest()[:16]
    if h in seen:
        raise RuntimeError(f"Loop detected: repeated call {tool_name}")
    seen.add(h)
    if len(seen) > max_steps:
        raise RuntimeError(f"Step budget exceeded: {max_steps}")
```

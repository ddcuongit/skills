# Message Batches — C#

## Message Batches API

```csharp
var batch = await client.Messages.Batches.Create(new() {
    Requests = [
        new() { CustomID = "req-1", Params = new() { Model = "claude-opus-4-8", MaxTokens = 1024, Messages = [...] } },
    ],
});
// Poll client.Messages.Batches.Retrieve(batch.ID) until ProcessingStatus == "ended",
// then iterate client.Messages.Batches.Results(batch.ID).
```

---

## Bản dịch tiếng Việt

# Message Batches — C#

## Message Batches API

```csharp
var batch = await client.Messages.Batches.Create(new() {
    Requests = [
        new() { CustomID = "req-1", Params = new() { Model = "claude-opus-4-8", MaxTokens = 1024, Messages = [...] } },
    ],
});
// Poll (thăm dò định kỳ) client.Messages.Batches.Retrieve(batch.ID) cho đến khi ProcessingStatus == "ended",
// sau đó lặp qua client.Messages.Batches.Results(batch.ID).
```


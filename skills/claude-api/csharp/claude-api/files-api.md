# Files API — C#

## Files API (Beta)

Files live under `client.Beta.Files` (namespace `Anthropic.Models.Beta.Files`). `BinaryContent` implicit-converts from `Stream` and `byte[]`.

```csharp
using Anthropic.Models.Beta.Files;
using Anthropic.Models.Beta.Messages;

FileMetadata meta = await client.Beta.Files.Upload(
    new FileUploadParams { File = File.OpenRead("doc.pdf") });

// Referencing the uploaded file requires Beta message types:
new BetaRequestDocumentBlock {
    Source = new BetaFileDocumentSource { FileID = meta.ID },
}
```

The non-beta `DocumentBlockParamSource` union has no file-ID variant — file references need `client.Beta.Messages.Create()`.

---

## Bản dịch tiếng Việt

# Files API — C#

## Files API (Beta)

Các file nằm dưới `client.Beta.Files` (namespace `Anthropic.Models.Beta.Files`). `BinaryContent` chuyển đổi ngầm từ `Stream` và `byte[]`.

```csharp
using Anthropic.Models.Beta.Files;
using Anthropic.Models.Beta.Messages;

FileMetadata meta = await client.Beta.Files.Upload(
    new FileUploadParams { File = File.OpenRead("doc.pdf") });

// Việc tham chiếu đến file đã upload đòi hỏi phải dùng các kiểu message Beta:
new BetaRequestDocumentBlock {
    Source = new BetaFileDocumentSource { FileID = meta.ID },
}
```

Union `DocumentBlockParamSource` không phải beta không có biến thể file-ID — các tham chiếu file cần dùng `client.Beta.Messages.Create()`.

---


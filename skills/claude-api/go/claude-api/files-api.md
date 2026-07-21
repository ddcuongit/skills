# Files API — Go

## Files API (Beta)

Under `client.Beta.Files`. Method is **`Upload`** (NOT `New`/`Create`), params struct is `BetaFileUploadParams`. The `File` field takes an `io.Reader`; use `anthropic.File()` to attach a filename + content-type for the multipart encoding.

```go
f, _ := os.Open("./upload_me.txt")
defer f.Close()

meta, err := client.Beta.Files.Upload(ctx, anthropic.BetaFileUploadParams{
    File:  anthropic.File(f, "upload_me.txt", "text/plain"),
    Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaFilesAPI2025_04_14},
})
// meta.ID is the file_id to reference in subsequent message requests
```

Other `Beta.Files` methods: `List`, `Delete`, `Download`, `GetMetadata`.

---

## Bản dịch tiếng Việt

# Files API — Go

## Files API (Beta)

Nằm dưới `client.Beta.Files`. Phương thức là **`Upload`** (KHÔNG PHẢI `New`/`Create`), struct tham số là `BetaFileUploadParams`. Trường `File` nhận vào một `io.Reader`; sử dụng `anthropic.File()` để đính kèm tên file + content-type cho việc mã hóa multipart.

```go
f, _ := os.Open("./upload_me.txt")
defer f.Close()

meta, err := client.Beta.Files.Upload(ctx, anthropic.BetaFileUploadParams{
    File:  anthropic.File(f, "upload_me.txt", "text/plain"),
    Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaFilesAPI2025_04_14},
})
// meta.ID chính là file_id dùng để tham chiếu trong các yêu cầu message tiếp theo
```

Các phương thức khác của `Beta.Files`: `List`, `Delete`, `Download`, `GetMetadata`.

---


# Files API — PHP

## Files API

```php
$file = $client->beta->files->upload(
    file: fopen('upload_me.txt', 'r'),
    betas: ['files-api-2025-04-14'],
);
// Reference $file->id as a file content block on ->beta->messages->create().
```

---

## Bản dịch tiếng Việt

# Files API — PHP

## Files API

```php
$file = $client->beta->files->upload(
    file: fopen('upload_me.txt', 'r'),
    betas: ['files-api-2025-04-14'],
);
// Reference $file->id as a file content block on ->beta->messages->create().
```

Ghi chú: Tham chiếu `$file->id` như một content block dạng file khi gọi `->beta->messages->create()`.

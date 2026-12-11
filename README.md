# Cleup Filesystem

A small, dependency-light filesystem abstraction for PHP. It provides **one unified API for all storage**: the same methods — `put()`, `get()`, `copy()`, `files()`, `upload()` and the rest — work identically on **local disk, FTP and SFTP**. Switching storage means changing configuration, not rewriting code. Also included: a ready-to-use upload pipeline with validation, name sanitizing, path placeholders and visibility (permissions) handling.

```php
// The same call — the only difference is the driver configuration:
$local->put('reports/q1.csv', $csv);   // saved on disk
$sftp->put('reports/q1.csv', $csv);    // saved on the remote server over SSH
$ftp->put('reports/q1.csv', $csv);     // ...or uploaded over FTP
```

## Requirements

- PHP 8.3 or newer
- `ext-fileinfo`
- `ext-ftp` (only when using the FTP driver)

## Installation

```bash
composer require cleup/filesystem
```

## Quick start

```php
<?php

use Cleup\Filesystem\Storage;
use Cleup\Filesystem\Filesystem;

Storage::configure([
    'driver' => 'local',
    'root' => __DIR__ . '/storage',
    'debug' => true,
]);

Storage::put('hello.txt', 'Hello, world!');
Storage::put('docs/readme.txt', 'Public file', Filesystem::VISIBILITY_PUBLIC);

echo Storage::get('hello.txt');                 // Hello, world!
echo Storage::size('hello.txt');                // 13
echo Storage::mimeType('hello.txt');            // text/plain
echo Storage::checksum('hello.txt');            // md5 hash
echo Storage::lastModified('hello.txt');        // unix timestamp

var_dump(Storage::exists('docs/readme.txt'));   // true
var_dump(Storage::fileExists('hello.txt'));     // true
var_dump(Storage::directoryExists('docs'));     // true
```

## Configuration

`Storage::configure()` stores global configuration and resets cached drivers. Passing `debug => true` makes the library throw exceptions instead of silently returning `false`.

> **Important:** this is the base configuration for the **default disk** — the one used by the `Storage` facade. It applies only to that single default driver and does **not** propagate to `Storage::driver($name, $config)` or `new Filesystem($config)`: those receive only their own explicit `$config` (plus the driver's built-in defaults). If you need the same options elsewhere, pass them explicitly:

```php
// Scoped to the default disk only:
Storage::configure(['root' => __DIR__ . '/storage', 'visibility' => 'public']);

// Not affected by configure() — needs its own config:
$ftp = Storage::driver('ftp', ['root' => '/public_html', /* ... */]);
$fs = new Filesystem(['root' => __DIR__ . '/storage']);
```

```php
use Cleup\Filesystem\Storage;
use Cleup\Filesystem\Filesystem;
use Cleup\Filesystem\Driver;

Storage::configure([
    'driver' => 'local',                 // default disk: local, ftp or sftp
    'root' => __DIR__ . '/storage',

    'debug' => true,

    // Upload defaults (see "Uploading files")
    'maxSize' => 15_000_000,
    'minSize' => 0,
    'limit' => 5,
    'allowUpload' => true,

    // Visibility / permissions
    'visibility' => Filesystem::VISIBILITY_PRIVATE,
    'directoryVisibility' => Filesystem::VISIBILITY_PRIVATE,
    'permissions' => [
        'file' => [
            'public' => 0644,
            'private' => 0600,
        ],
        'dir' => [
            'public' => 0755,
            'private' => 0700,
        ],
    ],

    // copy() / move() behaviour when $from === $to
    'copyIdenticalPath' => Driver::STRATEGY_TRY, // ignore | fail | try
    'moveIdenticalPath' => Driver::STRATEGY_TRY, // ignore | fail | try
    'retainVisibility' => true,
]);

// Read configuration back
$root = Storage::getConfig('root');
```

## Disks / drivers

There are three built-in drivers: `local`, `ftp` and `sftp`. All of them implement `DriverInterface`, so every operation documented in [File operations](#file-operations) works the same way on any driver — the `Storage` facade is just a shortcut to one (default) driver.

There are three ways to obtain a driver:

| Way | Caches | Use when |
| --- | --- | --- |
| `Storage::put(...)` etc. (facade) | one default driver per config | a single storage in the app |
| `Storage::driver($name, $config)` | yes, per name + config | a named storage used in several places |
| `Storage::manager($name, $config)` / `new Filesystem($config, $debug)` | no | multiple storages, DI into services, tests |

`Storage::driver()` and `Storage::manager()` both return a `DriverInterface` instance; the facade methods and instance methods are the same calls:

```php
use Cleup\Filesystem\Storage;
use Cleup\Filesystem\Filesystem;

$local = Storage::driver('local', [
    'root' => __DIR__ . '/storage',
]);

$ftp = Storage::driver('ftp', [
    'host' => 'ftp.example.com',
    'username' => 'user',
    'password' => 'secret',
    'root' => '/public_html',
    'port' => 21,
    'ssl' => false,
    'passive' => true,
    'timeout' => 90,
    'utf8' => false,
]);

$sftp = Storage::driver('sftp', [
    'host' => 'sftp.example.com',
    'username' => 'user',
    'password' => 'secret',
    'root' => '/var/www/storage',
    'port' => 22,
    'timeout' => 30,
    'maxTries' => 4,
    // 'privateKey' => '/path/to/id_ed25519',
    // 'passphrase' => 'key-passphrase',
    // 'useAgent' => false,
    // 'hostFingerprint' => 'aa:bb:cc:...',
]);

// Isolated manager: no global state at all
$fs = new Filesystem(['root' => __DIR__ . '/storage'], debug: true);
$disk = $fs->manager('local');
```

A few things worth knowing:

- **The whole API is the same on any driver.** Wherever the docs show `Storage::put(...)`, you can write `$disk->put(...)` on a driver from `driver()`, `manager()` or `new Filesystem`.
- **Connections are lazy.** FTP and SFTP drivers connect on the first real operation, not on `driver()`/`manager()`. FTP closes the connection when the adapter is destroyed (end of request); SFTP reconnects automatically if the connection drops (up to `maxTries`).
- **`path()` on the driver resolves paths against the driver's `root`** — useful to show users where a file actually landed: `$disk->path('reports/q1.csv')`.

### Working with the local driver

```php
use Cleup\Filesystem\Storage;

$disk = Storage::driver('local', [
    'root' => __DIR__ . '/storage',
    'lock' => true,          // LOCK_EX on writes
    'visibility' => 'private',
]);

$disk->put('reports/q1.csv', "id;amount\n1;100");
$disk->append('reports/q1.csv', "2;250");

echo $disk->get('reports/q1.csv');
echo $disk->size('reports/q1.csv');            // bytes
echo $disk->mimeType('reports/q1.csv');        // text/plain (finfo-based)
echo $disk->path('reports/q1.csv');            // absolute filesystem path

foreach ($disk->files('reports') as $file) {
    echo $file . PHP_EOL;                      // "reports/q1.csv"
}

$disk->copy('reports/q1.csv', 'backup/q1.csv');
$disk->setVisibility('backup/q1.csv', 'public');
$disk->delete('reports/q1.csv');
```

### Working with the FTP driver

The driver speaks the same API — the difference is only in configuration and transfer behaviour:

```php
use Cleup\Filesystem\Filesystem;

$ftp = Storage::driver('ftp', [
    'host' => 'ftp.example.com',
    'username' => 'user',
    'password' => 'secret',
    'root' => '/public_html',
    'ssl' => true,                 // FTPS
    'passive' => true,
]);

$ftp->put('imports/feed.xml', $xml);           // connects on first use
$xml = $ftp->get('imports/feed.xml');

if ($ftp->fileExists('imports/feed.xml')) {
    $ftp->delete('imports/feed.xml');
}

foreach ($ftp->files('imports') as $file) {    // remote listing
    echo $file . PHP_EOL;
}
```

Notes specific to FTP:

- `delete()` of a missing file is not an error (returns `true`);
- `move()`/`rename` behaviour for existing destinations depends on the server — see [Copy and move](#copy-and-move);
- set visibility with care: `setVisibility()` uses `SITE CHMOD`, which many shared FTP servers disable.

### Working with the SFTP driver

Password, private key and SSH-agent authentication are supported. Use `hostFingerprint` in production to protect against man-in-the-middle:

```php
use Cleup\Filesystem\Filesystem;

$sftp = Storage::driver('sftp', [
    'host' => 'sftp.example.com',
    'username' => 'deploy',
    'privateKey' => '/home/user/.ssh/id_ed25519',  // path or key contents
    // 'passphrase' => 'key-passphrase',
    'root' => '/var/www/storage',
    'hostFingerprint' => 'AbCd...',                // from: ssh-keygen -lf (the part after "SHA256:")
]);

$sftp->put('reports/q1.csv', "id;amount\n1;100");
$stream = $sftp->readStream('reports/q1.csv');     // stream without loading into memory

$listing = $sftp->fileMap('reports', true);        // name, size, lastModified (+ mimeType for files)

$sftp->delete('reports/q1.csv');
```

The authentication method is chosen by configuration: `privateKey` is used when set, otherwise SSH agent (`useAgent`), otherwise the password. If private key authentication fails and a `password` is configured, the password is tried as a fallback. If a private key is encrypted and no `passphrase` is given, `SftpLoadPrivateKeyException` is thrown.

### Passing a driver to upload()

`Storage::upload()` stores files through the default driver, but accepts any driver as the third argument — so the same validated upload can go to SFTP or FTP instead of local disk:

```php
use Cleup\Filesystem\Storage;

$sftp = Storage::driver('sftp', $sftpConfig);

$result = Storage::upload(
    $_FILES['attachment'],
    ['path' => 'uploads/{year}/{month}'],
    $sftp
);

echo $result['uploaded'][0]['absolutePath']; // path on the remote server
```

### Local driver options

| Option | Default | Description |
| --- | --- | --- |
| `root` | `''` | Base directory. Empty means "no root restriction". |
| `lock` | `false` | Use `LOCK_EX` when writing files. |
| `links` | `null` | `'skip'` skips symlinks; otherwise symlinks throw `SymbolicLinkEncounteredException`. |
| `mimeTypeDetector` | `null` | Custom `MimeTypeDetectorInterface`. |
| `finderMimeTypeDetect` | `false` | Detect MIME types while listing directories. |

### FTP driver options

| Option | Default | Description |
| --- | --- | --- |
| `host`, `username`, `password` | `''` | Connection credentials. |
| `root` | `''` | Remote base directory. |
| `port` | `21` | FTP port. |
| `ssl` | `false` | Use FTPS. |
| `timeout` | `90` | Connection timeout in seconds. |
| `utf8` | `false` | Send `OPTS UTF8 ON`. |
| `passive` | `true` | Passive transfer mode. |
| `transferMode` | `FTP_BINARY` | `FTP_BINARY` or `FTP_ASCII`. |
| `systemType` | `null` | `'unix'`, `'windows'` or `null` to auto-detect. |
| `useRawListOptions` | `null` | Force `LIST` options usage; `null` auto-detects. |
| `ignorePassiveAddress` | `null` | Ignore the passive IP returned by the server. |
| `timestampsOnUnixListingsEnabled` | `true` | Parse timestamps from Unix listings. |
| `recurseManually` | `true` | Recurse with repeated listings instead of `LIST -R`. |
| `provider`, `checker` | `null` | Custom connection provider / connectivity checker. |

### SFTP driver options

| Option | Default | Description |
| --- | --- | --- |
| `host`, `username` | `null` | Connection credentials. |
| `password` | `null` | Password authentication. |
| `privateKey` | `null` | Private key path or contents. |
| `passphrase` | `null` | Private key passphrase. |
| `useAgent` | `false` | Authenticate via SSH agent. |
| `root` | `''` | Remote base directory. |
| `port` | `22` | SFTP port. |
| `timeout` | `30` | Connection timeout in seconds. |
| `maxTries` | `4` | Reconnection attempts. |
| `hostFingerprint` | `null` | Expected host key fingerprint: MD5 or SHA-256 hex (`aa:bb:...` or `aabb...`) or SHA-256 base64 (the hash part of the `ssh-keygen -lf` output, without the `SHA256:` prefix). |
| `preferredAlgorithms` | `[]` | Preferred SSH algorithms. |
| `provider`, `connectivityChecker` | `null` | Custom provider / checker. |

All drivers also accept `permissions`, `visibility`, `directoryVisibility`, `mimeTypeDetector` and `finderMimeTypeDetect`.

## File operations

All examples below use the `Storage` facade; next to them the same operations are shown on a driver instance — the signatures are identical for every driver.

### Read and write

```php
use Cleup\Filesystem\Storage;
use Cleup\Filesystem\Filesystem;

// Strings
Storage::put('notes.txt', 'first line');
Storage::append('notes.txt', 'appended', PHP_EOL);
Storage::prepend('notes.txt', 'header', PHP_EOL);
Storage::replaceInFile('first', 'second', 'notes.txt');

// Streams
$in = fopen(__DIR__ . '/source.bin', 'rb');
Storage::writeStream('copies/source.bin', $in);
fclose($in);

$stream = Storage::readStream('copies/source.bin');
// ... read from $stream ...
fclose($stream);

// JSON helpers
Storage::put('config.json', json_encode(['debug' => true]));
$config = Storage::json('config.json'); // array|null (null = invalid JSON)
// Note: throws ReadFileException when the file is missing or unreadable.

// Checksums
$md5 = Storage::checksum('source.bin');
$sha256 = Storage::checksum('source.bin', ['checksum_algo' => 'sha256']);
```

The same methods on a driver instance — identical signatures, any driver (`local`, `ftp`, `sftp`):

```php
$disk = Storage::driver('local', ['root' => __DIR__ . '/storage']);
// $disk = Storage::driver('ftp', $ftpConfig);  // same calls, remote storage

// Strings
$disk->put('notes.txt', 'first line');
$disk->append('notes.txt', 'appended', PHP_EOL);
$disk->prepend('notes.txt', 'header', PHP_EOL);
$disk->replaceInFile('first', 'second', 'notes.txt');

// Streams
$in = fopen(__DIR__ . '/source.bin', 'rb');
$disk->writeStream('copies/source.bin', $in);
fclose($in);

$stream = $disk->readStream('copies/source.bin');
fclose($stream);

// JSON helpers
$config = $disk->json('config.json');

// Checksums
$md5 = $disk->checksum('source.bin');
```

### Directories, listing and finder

```php
use Cleup\Filesystem\Storage;
use Cleup\Filesystem\Interfaces\FinderAttributesInterface;

Storage::createDirectory('uploads/2026');

// Flat lists of paths
$files = Storage::files('uploads', true);        // recursively
$directories = Storage::directories('uploads');  // shallow

// Detailed recursive tree
$tree = Storage::fileMap('uploads', true);

// Finder: lazy filter/map/sort
$images = Storage::finder('uploads', true)
    ->filter(fn (FinderAttributesInterface $item): bool => $item->isFile())
    ->map(fn (FinderAttributesInterface $item): string => $item->path())
    ->toArray();

Storage::deleteDirectory('uploads/2026');
```

The same operations on a driver instance:

```php
$disk = Storage::driver('sftp', $sftpConfig);   // works the same over SFTP/FTP

$disk->createDirectory('uploads/2026');

$files = $disk->files('uploads', true);         // remote listing
$directories = $disk->directories('uploads');

$tree = $disk->fileMap('uploads', true);

$images = $disk->finder('uploads', true)
    ->filter(fn (FinderAttributesInterface $item): bool => $item->isFile())
    ->map(fn (FinderAttributesInterface $item): string => $item->path())
    ->toArray();

$disk->deleteDirectory('uploads/2026');
```

`Finder` returns attribute objects (`FileAttributes` / `DirectoryAttributes`) that expose `path()`, `type()`, `isFile()`, `isDir()`, `getVisibility()`, `lastModified()`, `size()` (files), `mimeType()` (files) and `jsonSerialize()`. Attributes can also be read using array access, e.g. `$item['path']`.

### Copy and move

```php
use Cleup\Filesystem\Storage;
use Cleup\Filesystem\Filesystem;
use Cleup\Filesystem\Driver;

Storage::copy('a.txt', 'b.txt', [
    Filesystem::OPTION_VISIBILITY => Filesystem::VISIBILITY_PUBLIC,
    Filesystem::OPTION_RETAIN_VISIBILITY => true,
    Filesystem::OPTION_COPY_IDENTICAL_PATH => Driver::STRATEGY_FAIL,
]);

Storage::move('inbox/a.txt', 'archive/a.txt', [
    Filesystem::OPTION_MOVE_IDENTICAL_PATH => Driver::STRATEGY_IGNORE,
]);
```

Identical-path strategies: `Driver::STRATEGY_TRY` (default), `Driver::STRATEGY_IGNORE`, `Driver::STRATEGY_FAIL`.

Overwrite behaviour when the destination already exists: `move()` and `copy()` replace an existing destination **file** for the `local` and `sftp` drivers (the same semantics as POSIX `rename()`); FTP servers usually refuse the rename instead — behaviour depends on the server. Existing destination **directories** are never replaced.

### Visibility

```php
use Cleup\Filesystem\Storage;
use Cleup\Filesystem\Filesystem;

Storage::put('public.txt', 'data', Filesystem::VISIBILITY_PUBLIC);
Storage::setVisibility('public.txt', Filesystem::VISIBILITY_PRIVATE);

$visibility = Storage::getVisibility('public.txt'); // "public" | "private"

Storage::createDirectory('private', [
    Filesystem::OPTION_DIRECTORY_VISIBILITY => Filesystem::VISIBILITY_PRIVATE,
]);
```

### Delete

```php
Storage::delete('a.txt');
Storage::delete(['a.txt', 'b.txt']);
```

## Uploading files

`Storage::upload()` validates uploaded files and stores them through the default driver (or a driver passed as the third argument).

```php
use Cleup\Filesystem\Storage;

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $result = Storage::upload($_FILES['file'], [
        'path' => 'uploads/{year}/{month}',
        'multiple' => true,
        'limit' => 5,
        'maxSize' => 5_000_000,
        'minSize' => 1,
        'mimeType' => ['image/jpeg', 'image/png'],
        'extension' => 'jpg,jpeg,png',
        'sort' => [1, 100, 20],
        'encryptName' => 'files/{uniqid}-{name}.{extension}',
        'calculateRealSize' => true,
        'ignoreErrors' => false,
    ]);

    header('Content-Type: application/json');
    echo json_encode($result, JSON_PRETTY_PRINT);
}
```

### Upload parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `path` | `''` | Destination directory. Placeholders are supported. |
| `multiple` | `false` | Allow multiple files. |
| `limit` | `5` | Maximum number of files in multiple mode. |
| `allowUpload` | `true` | Disable uploads while still returning validation results. |
| `maxSize` | `15_000_000` | Maximum file size in bytes. |
| `minSize` | `0` | Minimum file size in bytes. |
| `mimeType` | `[]` | Allowed MIME type(s): string or array. |
| `extension` | `[]` | Allowed extension(s): comma-separated string or array. |
| `sort` | `null` | Sort value (scalar) or map of file key => sort value. |
| `encryptName` | `null` | `true` for a hashed name, or a placeholder template string. |
| `calculateRealSize` | `true` | Read the real size with `fstat()` instead of trusting `$_FILES`. |
| `ignoreErrors` | `false` | Upload valid files even if some files failed validation. |
| `onStartProcess` | `null` | Callback before a file is validated (see `prepareUpload`). |
| `onEndProcess` | `null` | Callback after a file is validated. |

### Response

```php
[
    'status'   => true,                 // false if any error was collected
    'errors'   => [
        ['code' => 'incorrect_extension', 'key' => 0, 'name' => 'document.pdf'],
    ],
    'files'    => [ /* sanitized input files, including originalKey */ ],
    'prepared' => [ /* files that passed validation */ ],
    'uploaded' => [
        0 => [
            'name'         => 'encoded-or-original-name.jpg',
            'realName'     => 'photo.jpg',
            'path'         => 'uploads/2026/12/',
            'fullPath'     => 'uploads/2026/12/photo.jpg',
            'absolutePath' => '/var/www/storage/uploads/2026/12/photo.jpg',
            'mimeType'     => 'image/jpeg',
            'size'         => 123456,
            'sort'         => 1,
        ],
    ],
]
```

Error codes: `file_not_found`, `not_uploaded_file` (the `tmp_name` is not a real HTTP upload; skipped for files passed as prepared input), `upload_error` (non-zero `$_FILES[...]['error']`, e.g. `UPLOAD_ERR_PARTIAL`), `upload_is_not_available`, `multiple_mode_is_not_available`, `multiple_file_upload_limit`, `incorrect_extension` (case-insensitive: `Photo.JPG` matches `jpg`), `incorrect_mime_type`, `large_file_size`, `small_file_size`, `write_failed`.

A file with size `0` is always rejected with `small_file_size`, even when `minSize` is `0`.

`mimeType` in each `uploaded` entry is the type detected from the file content (falling back to the client-declared `$_FILES` type when detection fails).

### Validation only

```php
use Cleup\Filesystem\Storage;

$result = Storage::prepareUpload(
    $_FILES['file'],
    [
        'multiple' => true,
        'mimeType' => ['image/jpeg'],
        'extension' => 'jpg,jpeg',
        'maxSize' => 2_000_000,
    ],
    false,
    function (array $file, array $params, int $key, array &$errors, array &$toUpload, array $allFiles, bool $isPrepared): void {
        // called before the file is validated
    },
    function (array $file, array $params, int $key, array &$errors, array &$toUpload, array $allFiles, bool $isPrepared): void {
        // called after the file is validated
    },
);
```

`prepareUpload()` returns the same `status`, `errors`, `files` and `prepared` keys as `upload()` (without `uploaded`).

Files validated through `$_FILES` must be real HTTP uploads (`is_uploaded_file()` is verified). Only pass files via the `$isPrepared` flag (or as a plain list) if you fully trust their origin — that path skips the HTTP-upload check and reads whatever `tmp_name` points to.

## Path placeholders

`Storage::generatePath()` replaces placeholders in a path. When a file path is passed as the second argument, file-related placeholders are replaced too.

```php
use Cleup\Filesystem\Storage;

$path = Storage::generatePath(
    'uploads/{year}/{month}/{uniqid}-{name}.{extension}',
    'Photo.JPG'
);
```

Supported placeholders:

- Time: `{timestamp}`, `{timestamp:md5}`, `{year}`, `{year:md5}`, `{month}`, `{month:md5}`, `{day}`, `{day:md5}`, `{rand}`
- Identifiers: `{uniqid}`, `{uniqid:md5}`
- Legacy aliases: `{uniquid}`, `{uniquid:md5}`
- File-based (when `$filePath` is provided): `{name}`, `{name:uniqueHashedName}`, `{extension}`, `{basename}`, `{dirname}`

## Helpers

```php
use Cleup\Filesystem\Storage;

Storage::sanitizeName('my photo: 1.jpg');       // "my_photo__1.jpg"
Storage::toString('Hello world');               // "Hello world"
Storage::isExtension('photo.jpg', 'jpg,png');   // true
Storage::isMimeType('image/jpeg', $path);       // true when $path contains a JPEG
Storage::getRealSize($path);                    // int

// Turn $_FILES input into a list of normalized file arrays
$files = Storage::sanitizeFileVariables($_FILES['file']);

// Whether an array looks like $_FILES data
$isUpload = Storage::isFileVariables($_FILES['file']);
$isMultiple = Storage::isFileVariables($_FILES['file'], true);
```

## Error handling

Error behaviour differs by operation group:

**Read / metadata operations always throw on failure**, regardless of `debug`: `get()`, `readStream()`, `json()`, `size()`, `lastModified()`, `getVisibility()`, `checksum()` (only for an unsupported algorithm — it returns `false` unless `debug` is enabled). If a file is missing or unreadable, `get()` and `json()` throw `ReadFileException` — `json()` returns `null` only when the file is readable but contains invalid JSON.

Two exceptions to this rule: `mimeType()` returns `false` when the type cannot be determined (it throws `RetrieveMetadataException` only when `debug` is enabled), and `exists()` / `fileExists()` / `directoryExists()` never throw on a missing path — they return `false`; exceptions surface only from connection failures (FTP/SFTP).

**Write / modify operations** (`put()`, `writeStream()`, `copy()`, `move()`, `delete()`, `deleteDirectory()`, `createDirectory()`, `setVisibility()`) throw dedicated exceptions when `debug` is enabled, and return `false` when it is not:

```php
use Cleup\Filesystem\Storage;

Storage::configure([
    'root' => __DIR__ . '/storage',
    'debug' => true, // can be switched back off by configure(['debug' => false])
]);
```

Each operation has a dedicated exception: `ReadFileException`, `WriteFileException`, `CopyFileException`, `MoveFileException`, `CreateDirectoryException`, `DeleteFileException`, `DeleteDirectoryException`, `RetrieveMetadataException`, `SetVisibilityException`, `FinderException`, `SymbolicLinkEncounteredException`, `InvalidVisibilityProvidedException`, `InvalidChecksumAlgoException`, `InvalidStreamProvidedException`, `UnregisteredDriverException`, `DriverMethodException`, plus FTP/SFTP connection exceptions.

Exceptions expose useful context where applicable: `path()`, `from()`, `to()`, `reason()` and `operation()`.

## License

MIT. See [LICENSE.md](LICENSE.md).

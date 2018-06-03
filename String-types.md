Mnemonics:

- **P**inned memory (unpinned = **Q**, the next letter)
- **O**ffset stored to support slicing (no offset = **A**, for pronounceability)
- **S**trict (lazy = **L**)

| Type (hackage) | Module (hackage) | Type (mitchell-stdlib) | Module (mitchell-stdlib) | Pinned | Supports slicing | Strict | Character set 
|---|---|---|---|---|---|---|---|
| `ByteString` | `Data.ByteString` | | `Str.Pos.Binary` | ✓ | ✓ | ✓ | Binary
| `ByteString` | `Data.ByteString.Base16` | | `Str.Pos.Hexadecimal` | ✓ | ✓ | ✓ | Hexadecimal
| `ByteString` | `Data.ByteString.Char8` | | `Str.Pos.Latin1` | ✓ | ✓ | ✓ | Latin-1
| `ByteString` | `Data.ByteString.UTF8` | | `Str.Pos.Unicode` | ✓ | ✓ | ✓ | Unicode (UTF-8)
| `ByteString` | `Data.ByteString.Lazy` | | `Str.Pol.Binary` | ✓ | ✓ | | Binary
| `ByteString` | `Data.ByteString.Base16.Lazy` | | `Str.Pol.Hexadecimal` | ✓ | ✓ | | Hexadecimal
| `ByteString` | `Data.ByteString.Lazy.Char8` | | `Str.Pol.Latin1` | ✓ | ✓ | | Latin-1
| `ByteString` | `Data.ByteString.Lazy.Utf8` | | `Str.Pol.Unicode` | ✓ | ✓ | | Unicode (UTF-8)
| `Text` | `Data.Text` | | `Str.Qos.Unicode` | | ✓ | ✓ | Unicode (UTF-16)
| `Text` | `Data.Text.Lazy` | | `Str.Qol.Unicode` | | ✓ | | Unicode (UTF-16)
| `ShortByteString` | `Data.ByteString.Short` | | `Str.Qas.Binary` | | | ✓ | Binary
| `ShortText` | `Data.Text.Short` | | `Str.Qas.Unicode` | | | ✓ | Unicode (UTF-8)

Same table but with lazy types removed:

| Type (hackage) | Module (hackage) | Type (mitchell-stdlib) | Module (mitchell-stdlib) | Pinned | Supports slicing | Character set 
|---|---|---|---|---|---|---|---|
| `ByteString` | `Data.ByteString` | | `Str.Po.Binary` | ✓ | ✓ | Binary
| `ByteString` | `Data.ByteString.Base16` | | `Str.Po.Hexadecimal` | ✓ | ✓ | Hexadecimal
| `ByteString` | `Data.ByteString.Char8` | | `Str.Po.Latin1` | ✓ | ✓ | Latin-1
| `ByteString` | `Data.ByteString.UTF8` | | `Str.Po.Unicode` | ✓ | ✓ | Unicode (UTF-8)
| `Text` | `Data.Text` | | `Str.Qo.Unicode` | | ✓ | Unicode (UTF-16)
| `ShortByteString` | `Data.ByteString.Short` | | `Str.Qa.Binary` | | | Binary
| `ShortText` | `Data.Text.Short` | | `Str.Qa.Unicode` | | | Unicode (UTF-8)
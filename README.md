# Apple .clang-format

A `.clang-format` configuration that matches Apple's Objective-C and C++ code style as closely as possible. Compatible with modern Xcode (15+) and clang-format 16+.

## Installation

### 1. Install clang-format via Homebrew

```sh
brew install clang-format
```

Verify the installation:

```sh
clang-format --version
```

### 2. Add the config file to your project

Copy `_clang-format` to the root of your project and rename it `.clang-format`:

```sh
cp _clang-format /path/to/your/project/.clang-format
```

Or use it as a dotfile directly by downloading it:

```sh
curl -o .clang-format https://raw.githubusercontent.com/haaakon/Apple-clang-format/master/_clang-format
```

---

## Usage

### Command Line

Format a single file in-place:

```sh
clang-format -i MyFile.m
```

Format all Objective-C and C++ files recursively:

```sh
find . -name "*.m" -o -name "*.mm" -o -name "*.h" -o -name "*.cpp" | xargs clang-format -i
```

Check formatting without modifying files (useful in CI):

```sh
clang-format --dry-run --Werror MyFile.m
```

### Xcode Build Phase

You can run clang-format automatically as an Xcode build phase to keep your code formatted on every build.

1. In Xcode, select your target and go to **Build Phases**.
2. Click **+** and choose **New Run Script Phase**.
3. Paste the following script:

```sh
if which clang-format > /dev/null; then
  find "${SRCROOT}" \
    \( -name "*.m" -o -name "*.mm" -o -name "*.h" -o -name "*.cpp" \) \
    -not -path "*/Pods/*" \
    -not -path "*/.build/*" \
    | xargs clang-format -i
else
  echo "warning: clang-format not found. Install via: brew install clang-format"
fi
```

4. Optionally uncheck **Based on dependency analysis** so it runs on every build.

### Git Pre-commit Hook

To format staged files before each commit, add this to `.git/hooks/pre-commit`:

```sh
#!/bin/sh
FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '\.(m|mm|h|cpp|cc)$')
if [ -n "$FILES" ]; then
  echo "$FILES" | xargs clang-format -i
  echo "$FILES" | xargs git add
fi
```

Make it executable:

```sh
chmod +x .git/hooks/pre-commit
```

---

## Key Settings

| Setting | Value | Notes |
|---|---|---|
| `ColumnLimit` | `120` | Modern standard for wide monitors |
| `IndentWidth` | `4` | Apple standard |
| `UseTab` | `Never` | Spaces only |
| `ObjCBlockIndentWidth` | `4` | Matches `IndentWidth` |
| `ObjCSpaceAfterProperty` | `true` | `@property (nonatomic) ...` |
| `ObjCSpaceBeforeProtocolList` | `false` | `id<Protocol>` not `id <Protocol>` |
| `BreakBeforeBraces` | `Attach` | K&R / Apple brace style |
| `PointerAlignment` | `Right` | `NSString *foo` not `NSString* foo` |
| `Standard` | `Latest` | C++20 and beyond |

---

## Compatibility

- Xcode 15 and later (bundled clang-format based on LLVM 16+)
- Standalone clang-format 14+ (some options require 16+)
- Install the latest via `brew install clang-format` for full compatibility

---

## Issues

Please open a pull request if you spot any attributes that should be altered to better match Apple's style. Update the **Key Settings** table above if you change the format file.

---

## License

MIT

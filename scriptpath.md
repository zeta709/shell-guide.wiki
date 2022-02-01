``` sh
if [ -n "$BASH_VERSION" ]; then
    # http://stackoverflow.com/questions/59895
    spath="$(unset CDPATH && cd -- "$(dirname "${BASH_SOURCE[0]}")" >/dev/null 2>&1 && pwd -P)"
elif [ -n "$ZSH_VERSION" ]; then
    # https://stackoverflow.com/questions/9901210
    spath="${${(%):-%x}:A:h}"
else
    # https://stackoverflow.com/questions/29832037
    spath=$(unset CDPATH && cd -- "$(dirname -- "$0")" >/dev/null 2>&1 && pwd -P)
fi
```

The exact function for POSIX is too complex. Refer the answer in https://stackoverflow.com/questions/29832037.

1. http://stackoverflow.com/questions/59895
2. https://stackoverflow.com/questions/9901210
3. https://stackoverflow.com/questions/29832037
``` sh
if [ -n "$BASH_VERSION" ]; then
    # http://stackoverflow.com/questions/59895
    scriptpath="$(unset CDPATH && cd -- "$(dirname "${BASH_SOURCE[0]}")" >/dev/null 2>&1 && pwd -P)"
elif [ -n "$ZSH_VERSION" ]; then
    # https://stackoverflow.com/questions/9901210
    scriptpath="${${(%):-%x}:A:h}"
else
    # https://stackoverflow.com/questions/29832037
    scriptpath=$(unset CDPATH && cd -- "$(dirname -- "$0")" >/dev/null 2>&1 && pwd -P)
fi
```

1. http://stackoverflow.com/questions/59895
2. https://stackoverflow.com/questions/9901210
3. https://stackoverflow.com/questions/29832037
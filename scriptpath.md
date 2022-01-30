> **Note**: this is WIP


``` sh
if [ -n "$BASH_VERSION" ]; then
    scriptpath="$(unset CDPATH && cd -- "$(dirname "${BASH_SOURCE[0]}")" >/dev/null 2>&1 && pwd -P)"
elif [ -n "$ZSH_VERSION" ]; then
    scriptpath="${${(%):-%x}:A:h}"
else                                                                                                                                                                                                                   
    scriptpath=$(unset CDPATH && cd -- "$(dirname -- "$0")" >/dev/null 2>&1 && pwd -P)
fi
```
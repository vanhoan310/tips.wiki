# 1. Delete multiple screen start with data*:
`screen -ls  | egrep "^\s*[0-9]+.data*" | awk -F "." '{print $1}' | xargs kill`


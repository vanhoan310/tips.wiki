# 1. Delete multiple screen start with data*:
`screen -ls  | egrep "^\s*[0-9]+.data*" | awk -F "." '{print $1}' | xargs kill`

[https://serverfault.com/questions/96406/kill-a-screen-but-not-all-screens](https://serverfault.com/questions/96406/kill-a-screen-but-not-all-screens)

2. Kill a screen
Crl + A -> K -> y
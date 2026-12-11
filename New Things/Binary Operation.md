### Binary Operations

Before proceeding, it is worth visiting binary operations. A binary operation works on bits, i.e., zeroes and ones. An operation takes one or two bits and returns one bit. Let’s explain in more depth and consider the following three binary operations: `&`, `|`, and `!`.

`&` (And) takes two bits and returns 0 unless both inputs are 1, as shown in the table below.

|Input 1|Input 2|Input1 `&` Input 2|
|---|---|---|
|0|0|0|
|0|1|0|
|1|0|0|
|1|1|1|

`|` (Or) takes two bits and returns 1 unless both inputs are 0. This is shown in the table below.

|Input 1|Input 2|Input 1 `\|` Input 2|
|---|---|---|
|0|0|0|
|0|1|1|
|1|0|1|
|1|1|1|

`!` (Not) takes one bit and inverts it; an input of 1 gives 0, and an input of 0 gives 1, as shown in the table below.

| Input 1 | `!` Input 1 |
| ------- | ----------- |
| 0       | 1           |
| 1       | 0           |

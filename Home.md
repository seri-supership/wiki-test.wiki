#Update.rb概要
update.rbとは、adsvrに案件情報を送信するためのバッチの総称です。
```mermaid
graph TD
    gen[Generator]
    rgn[Regenerator]
    ext[Extract]
    res[Resume]
    gen-->ext
    ext-->res
```


# test
```mermaid
sequenceDiagram
  A->> B: Query
  B->> C: Forward query
  Note right of C: Thinking...
  C->> B: Response
  B->> A: Forward response
```

# test
```mermaid
graph TB
    c1-->a2
    subgraph one
    a1-->a2
    end
    subgraph two
    b1-->b2
    end
    subgraph three
    c1-->c2
    end
```
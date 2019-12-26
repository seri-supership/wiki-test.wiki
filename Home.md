# Update.rb概要
update.rbとは、adsvrに案件情報を伝達するためのバッチ群の総称です。
```mermaid
graph LR
	wo[Weborder]
    pg[postgre]
    subgraph wj
        gen[Generator]
        reg[Regenerator]
    end
    subgraph wb
        ext[Extract]
        res[Resume]
    end
    subgraph adsvr
        tc[TokyoCabinet]
        ads[soadsvr]
    end
    wo-->pg
    pg-->gen
    pg-->ext
    pg-->reg
    gen-->ext
    reg-->ext
    ext-->res
    res-->tc
    tc-->ads
```

## Generator
## Regenerator
## Extract
## Resume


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
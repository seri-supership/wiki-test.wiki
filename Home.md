```mermaid
gantt
    title ExtractとResumeの実行タイムライン
    dateFormat  mm
    axisFormat  

    section Extract
    08-14: 08, 14
    23-29: 23, 29
    38-44: 38, 44
    53-59: 53, 59

    section Resume(Lane1)
    00-07: 00, 07
    15-22: 15, 22
    30-37: 30, 37
    45-52: 45, 52

    section Resume(Lane2)
    04-11: 04, 11
    19-26: 19, 26
    34-41: 34, 41
    49-56: 49, 56
```

```mermaid
graph LR
    subgraph postgre
    	pg[some tables]
        adsvr_schedules
    end
    res(Resume)
    rtch[runtime tch]
    stch[schedule tch]
    push[push.msgpack.tar]
    partial["partial.tar<br>(adsvr別データ)"]

    etch[extract tch]-->res
    pg-->res
    res-->pg
    res-->|Pushした案件予算など|adsvr_schedules
    res-->rtch
    rtch-->res
    res-->stch
    stch-->res
    res-->push
```
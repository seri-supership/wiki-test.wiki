```mermaid
gantt
    title ExtractとResumeの実行タイムライン
    dateFormat  mm
    axisFormat  %M

    section Extract
    08-15: e1, 08, 15
    10-20: e2, 10, 20
```

    section Resume
    00-07: r1, 00, 8mm
    00-07: r4, 0mm, 8mm

    section Gap
    00-07: g1, after r4, 8mm
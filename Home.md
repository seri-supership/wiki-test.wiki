```mermaid
gantt
    title ExtractとResumeの実行タイムライン
    dateFormat  mm
    axisFormat  %M

    section Extract
    08-15: e1, 8mm, 15mm
    10-20: e2, 10mm, 20mm
```

    section Resume
    00-07: r1, 0mm, 8mm
    00-07: r4, 0mm, 8mm

    section Gap
    00-07: g1, after r4, 8mm
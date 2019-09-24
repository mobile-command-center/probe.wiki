insert
```
mutation {
  createConsultation(input: {
    WRTR_ID: "11231"
    EE_ID: "2121312"
    C_TELL: "01093616635",
    MEMO: "메모니라",
    P_SUBSIDY_AMT: "70000"
  }){
    CONST_ID
  }
}
```

update
```
mutation {
  updateConsultation(input: {
    CONST_ID: "24778120-559c-4386-a023-8ac145c0c2bc"
    MEMO: "메모니라 업데이트 한다",
  }){
    CONST_ID
  }
}
```
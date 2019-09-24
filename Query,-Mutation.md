insert
```
# Write your query or mutation here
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
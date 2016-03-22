# StartFitnesse

D:\java\fitnesse>java -jar fitnesse-standalone.jar -p 8090

http://localhost:8090

http://fitnesse.org/FitNesse.UserGuide.WritingAcceptanceTests.SliM

# Integrated tools

## Sikuli: web app
## AutoITX: desktop app
## STAF: dung de chay tu commmand line tu may nay dieu khien qua may khac no co bo lenh cua no

#TestDecisionTable

`!define TEST_SYSTEM {slim}`
`{{{!path D:\java\fitnesse\FitNesseRoot\*jar}}}`
`!path FitNesseRoot\bin\*jar`
`|import  |`
`|org.slim|`

`!define COLLAPSE_SETUP {true}`
`!define COLLAPSE_TEARDOWN {true}`


`|should I buy milk                                              |`
`|cash in wallet|credit card|pints of milk remaining|go to store?|`
`|0             |no         |0                      |no          |`
`|10            |no         |0                      |yes         |`
`|0             |yes        |0                      |yes         |`
`|10            |yes        |0                      |yes         |`
`|0             |no         |1                      |no          |`
`|10            |no         |1                      |no          |`
`|0             |yes        |1                      |no          |`
`|10            |yes        |1                      |nope        |`


`|should I buy milk                                 |`
`|cash in wallet|credit card|pints of milk remaining|`
`|0             |no         |0                      |`

 
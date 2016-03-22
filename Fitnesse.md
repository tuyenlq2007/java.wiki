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

 

# TestOnlineRentalApplication
 
`!define TEST_SYSTEM {slim}`
`!path FitNesseRoot\bin\*jar`
`!path FitNesseRoot\lib\*jar`

`|import                                               |`
`|com.elbowspace.fitnesse.slim.page                    |`
`|com.elbowspace.finesse.setup                         |`
`|com.fitnesse.core.selenium.api.SeleniumSession       |`
`|com.fitnesse.core.selenium.page.RentalApplicationPage|`
`|org.openqa.selenium.By                               |`
`|org.openqa.selenium.WebDriver                        |`


`|script|!-FixtureSetUp-!|`
`|cleanLog               |`
`|setUpLog               |`


`|script           |!-FixtureSubmitRentalApplication-!  |`
`|fillPersonalInfor|!-tuyen.lq@cosatech-vn.com-!||Hawaii|`
`|show             |getEmail                            |`
`|show             |getState                            |`


`|!-Query:FixtureSelectRentalApplication-!|`
`|EMAIL                          |STATE   |`
`|!-tuyen.lq@cosatech-vn.com-!   |Hawaii  |`

`|!-FixtureShouldCloseBrowser-!   |`
`|!-FlagCloseBrowser-!|closeStore?|`
`|true                |yes        |`

## com.elbowspace.fitnesse.slim.page
### FixtureSubmitRentalApplication.java

`package com.elbowspace.fitnesse.slim.page;`

`import com.fitnesse.core.selenium.page.RentalApplicationPage;`

`//Script table`
`public class FixtureSubmitRentalApplication {`
	`final RentalApplicationPage rentAppPage;`
	`public FixtureSubmitRentalApplication() {`
		`rentAppPage = new RentalApplicationPage();`
	`}`

	`public boolean fillPersonalInfor(final String eMail, final String state) {`
		`//final RentalApplicationPage rentAppPage = new RentalApplicationPage();`
		`rentAppPage.fillPersonalInformation(eMail, state);`
		`try {`
			`return eMail.equals(rentAppPage.getEmail())`
					`&& state.equals(rentAppPage.getSate());`
		`} finally {`
			`//SeleniumSession.getInstance().closeWebdriver();`
		`}`

	`}`

	`public String getEmail() {`
`//		return System.getProperty("user.dir")`
`//				+ File.separator + "properties" + File.separator ;`
		`return rentAppPage.getEmail();`
	`}`

	`public String getState() {`
		`return rentAppPage.getSate();`
	`}`
	
`}`



#TestBatchSql
 
`!define TEST_SYSTEM {slim}`
`!path FitNesseRoot\bin\*jar`
`|import                            |`
`|com.elbowspace.fitnesse.slim.batch|`



`!define COLLAPSE_SETUP {true}`
`!define COLLAPSE_TEARDOWN {true}`

`|Query:employees hired|select * from test_table1       |`
`|employee number      |first name|last name|hire date  |`
`|1429                 |Bob       |Martin   |10-Oct-1974|`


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


## com.elbowspace.fitnesse.slim.batch

### EmployeesHired.java
`package com.elbowspace.fitnesse.slim.batch;`

`import java.sql.*;`
`import java.util.ArrayList;`
`import java.util.Arrays;`
`import java.util.List;`

`//QueryTable`
`public class EmployeesHired {`
	`private final String sqlquery;`

	`public EmployeesHired(final String sqlquery) {`
		`this.sqlquery = sqlquery;`
	`}`

	`public void table(final List<List<String>> table) {`
		`// optional function`
	`}`

	`public List<List<List<String>>> query() throws ClassNotFoundException,`
			`SQLException {`
		`final List<List<List<String>>> el;`
		`el = new ArrayList<List<List<String>>>();`
		`/*`
		 `* el.add(new ArrayList(Arrays.asList( Arrays.asList("employee number",`
		 `* "1429"), Arrays.asList("first name", "Bob"),`
		 `* Arrays.asList("last name", "Martin"), Arrays.asList("hire date",`
		 `* "10-Oct-1974")))); //2nd row el.add(new ArrayList(Arrays.asList(`
		 `* Arrays.asList("employee number", "8832"), Arrays.asList("first name",`
		 `* "James"), Arrays.asList("last name", "Grenning"),`
		 `* Arrays.asList("hire date", "15-Dec-1979"))));`
		 `*/`

		`Class.forName("org.h2.Driver");`
		`Connection conn = DriverManager.getConnection("jdbc:h2:~/test", "sa",`
				`"");`
		`// add application code here`
		`Statement stat = conn.createStatement();`
		`ResultSet rs;`
		`// rs = stat.executeQuery("select * from test_table1");`
		`rs = stat.executeQuery(sqlquery);`
		`while (rs.next()) {`
			`el.add(new ArrayList(Arrays.asList(`
					`Arrays.asList("employee number", "1429"),`
					`Arrays.asList("first name", rs.getString("col2")),`
					`Arrays.asList("last name", rs.getString("col3")),`
					`Arrays.asList("hire date", "10-Oct-1974"))));`

			`// System.out.println(rs.getString("col2"));`
			`// System.out.println(rs.getString("col3"));`
		`}`
		`stat.close();`
		`conn.close();`

		`return el;`

		`/*`
		 `* return asList( // table level asList( // row level`
		 `* asList("company number", "4808147"), // cell column name, value`
		 `* asList("employee number", "1429"), asList("first name", "Bob"),`
		 `* asList("last name", "Martin"), asList("hire date", "10-Oct-1974") ),`
		 `* asList( asList("company number", "5123122"),`
		 `* asList("employee number", "8832"), asList("first name", "James"),`
		 `* asList("last name", "Grenning"), asList("hire date", "15-Dec-1979") )`
		 `* );`
		 `*/`
	`}`

`}`

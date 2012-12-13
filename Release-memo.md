Release the snapshot
`mvn clean deploy`

Prepare the jar with dependencies
`mvn assembly:assembly`
copy-paste the file into the github-pages branches (jar folder)
update link

commit

Release procedure
`mvn release:clean`

`mvn release:prepare`

`mvn release:perform`

sign on: https://oss.sonatype.org/index.html
--> Staging repositories --> close --> release

`mvn clean`

commit

update wiki

update gh-pages

Download java doc from [Maven](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22Brain%22)
Put it in `javadoc` folder on the gh-pages

update reference on the web page to the jar with dependencies
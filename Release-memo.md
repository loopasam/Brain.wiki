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

update reference on the web page to the jar with dependencies
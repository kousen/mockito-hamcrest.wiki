== Mockito and the Hamcrest Matchers

O'Reilly Media course for https://www.safaribooksonline.com[Safari Books Online]

Ken Kousen +
ken.kousen@kousenit.com +
https://www.kousenit.com +
https://twitter.com/kenkousen[@kenkousen]

This document is for notes that come up during class. It's also an easy way to share code and other materials.

- GitHub repo for solutions: https://github.com/kousen/mockito-hamcrest

After cloning the repository, open a command prompt and type:

`> gradlew build`

(NOTE: use `./gradlew` on Un*x based systems)
This will download the gradle wrapper and store it under `~/.gradle/wrapper/dists`

=== To import into an IDE

IntelliJ IDEA:: Import the build.gradle file

Eclipse (and Eclipse-based tools)::

. `gradlew cleanEclipse eclipse`
. File -> Import… -> Existing Projects Into Workspace
. Navigate to the root of the project and say OK

When you run `gradlew build`, the output test report is under
	`<project>/build/reports/tests/test/index.html` -> open that in browser

=== To set a proxy for Gradle:

Docs: https://docs.gradle.org/current/userguide/build_environment.html#sec:accessing_the_web_via_a_proxy

Create a file called `gradle.properties` in either the root of the project or in the `~/.gradle` folder (you may have to create that folder)

Inside that file, add

systemProp.http.proxyHost=www.somehost.org
systemProp.http.proxyPort=8080
systemProp.http.proxyUser=userid
systemProp.http.proxyPassword=password
systemProp.http.nonProxyHosts=*.nonproxyrepos.com|localhost
systemProp.https.proxyHost=www.somehost.org
systemProp.https.proxyPort=8080
systemProp.https.proxyUser=userid
systemProp.https.proxyPassword=password
systemProp.https.nonProxyHosts=*.nonproxyrepos.com|localhost


=== Hamcrest Matchers


=== Mockito


== References



- *Modern Java Recipes* (book)
https://www.safaribooksonline.com/library/view/modern-java-recipes/9781491973165/

- *Gradle Recipes for Android* (book)
https://www.safaribooksonline.com/library/view/gradle-recipes-for/9781491947272/

- *Making Java Groovy* (book)
https://www.safaribooksonline.com/library/view/making-java-groovy/9781935182948/


https://www.safaribooksonline.com/search/?query=kousen&extended_publisher_data=true&highlight=true&is_academic_institution_account=false&source=user&include_assessments=false&include_case_studies=true&include_courses=true&include_orioles=true&include_playlists=true&formats=live%20online%20training&sort=relevance[My current list of training courses]

https://www.safaribooksonline.com/search/?query=kousen&extended_publisher_data=true&highlight=true&is_academic_institution_account=false&source=user&include_assessments=false&include_case_studies=true&include_courses=true&include_orioles=true&include_playlists=true&formats=video&sort=relevance[My current video courses]

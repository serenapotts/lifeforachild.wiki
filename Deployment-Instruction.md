# Create a release branch

Checking out code, make sure it builds correctly, all tests should pass. Create a release branch:
    
    git co -b release-001
    git push origin release-001

# Build a Staging artefact
To build, please do the following:

* Modify `database.properties`, update the database config to point to staging
* Modify `web.xml,` update all reference to `lifeforachild` to `lifeforachild-staging`
* Run `mvn clean install` to build the war file

# Build for Production

It is recommended to take the war in staging, modify configuration and deploy to Production. The reason is staging has been tested by users.

Steps:

* Copy the staging war to a `~/installs/release-yyyymmdd`
* Go to that directory: cd `~/installs/release-yyyymmdd`
* Create a temp directory: `mkdir temp-war`
* Go to that directory: `cd temp-war`
* Expand the war: `jar xvf ../lifeforachild-staging.war`
* Modify `database.properties`: point to Production
* Modify `web.xml`: update all `lifeforachild-staging` to `lifeforachild` (in vi: %s/-staging//g)
* Create the war: `jar cvf ../lifeforachild.war .`
* Copy the newly created war into the right Tomcat/webapps directory.

# Future Plan

As you can see, the steps above is quite manual and error prone. We should create both staging and production artefacts as part of the build.
We might be able to store build artefact in Dropbox. At deployment time, we can have deployment script that will download certain artifacts
and place into the right place. All secrets / keys should not be in the build artefacts and should be in Home directory on the server (as per current).

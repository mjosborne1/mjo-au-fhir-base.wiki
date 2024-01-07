### Steps to make changes to the fork, create a new branch and merge

mjo-au-fhir-base is a fork of [au-fhir-base](https://github.com/hl7au/au-fhir-base)

In mjo-au-fhir-base root folder

      git remote add upstream https://github.com/hl7au/au-fhir-base
      git fetch upstream
      git checkout master
      git merge upstream/master
      git push origin master
      git branch new-branch-name
      git checkout new-branch-name

Work on the branch
run a build
test the build

      git commit -am "Changes for xxxx" 
      git push

* Create the Pull Request in https://github.com/hl7au/au-fhir-base here... [Pulls](https://github.com/hl7au/au-fhir-base/pulls)
* Update the Issue and include a reference to the Pull Request
* Add the update to the Zulip channel https://chat.fhir.org/#narrow/stream/179173-australia/topic/au-base.20progress



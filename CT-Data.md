# My CT Data Page

## Lessons Learned       
### Ubuntu
* Move toolbar

`gsettings set com.canonical.Unity.Launcher launcher-position Left`
* Ubuntu version

`lsb_release -a`

### GitHub

## Projects     
### distribution of home sales
### student enrollment

## Resources
1. <http://frictionlessdata.io/>

## General Notes

Processing Steps:

1. Create working directory in local environment (creating origin for git transfers) **Must have no spaces!**

2. a. Run cookiecutter from this directory to set up datapackage.json file and folder structure for github repo
`cookiecutter https://github.com/CT-Data-Collaborative/ctdata-dataset-cookiecutter`

   b. In cookiecutter, make sure Project Name has no spaces (this is what creates folder name.) Most entries can be found from existing Yaml sheet, or source website. 

3. Create repo on github (in-this-format)

4. Push folder structure to github repo (may need to run touch .keep in empty folders so they may be pushed)

5. Download raw data from source to "raw" folder

6. Write processing script

7. Write dataset tests in parallel to writing processing script "test-driven development"

8. Commit scripts at logical steps throughout process

9. Run pytests (include sub steps here....)

10. Push final scripts, tests, processed data to github repo

11. Publish (include sub steps here...)



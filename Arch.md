# Overview

This project is about the thing i love the most, spreading DOOM accross the world and my friends.

so i tought how can i make my friends meet thier doom on thier favorite OS, linux?

DOOM terminal it is!

# TASK and Dev process
My mission this project is:

- Contenrise DOOM app with GUI and Sound ( Create a container that will be able to output the sound and GUI of the terminal game - container desktop app )
- Create CI for testing and creating a new docker image artifact after an update push
- Create CD to deploy the artifact on a staging area to see if the game runs with the new feature
- Create a staging area to test the playability of the app
- save game data and progress?

# New Tech

- learn DOOM C source code or zig code from open source project
- Learn Linux administration of Gui and sound componenets
- GitLab CI

# THE HOW

- Source Control: GitLab, monorepo with a feature branch, main branch is production
- Terraform to set up the infra, for the staging, dev and production (will work with ubuntu desktop or EC2 with an ubuntu image)
- Ansibe for the CD, spread the artifact and run it via all machines
- GitLab CI for the CI , testing, building a new docker image version and pushing to dockerhub
- Monitoring? ( not sure what to use and how)




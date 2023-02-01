## EBRAINS Metadata Wizard - Backend

The backend server require the following environment variables to be set:

  - RELAY_HOST
  - EMAIL_ADDRESS_SENDER
  - EMAIL_ADDRESS_CURATION_SUPPORT
  - OIDC_CLIENT_SECRET


To set environment variables locally
  - <a href="https://docs.oracle.com/en/database/oracle/machine-learning/oml4r/1.5.1/oread/creating-and-modifying-environment-variables-on-windows.html#GUID-DD6F9982-60D5-48F6-8270-A27EC53807D0"> Set environment variables on Windows</a> - [See also this](https://learn.microsoft.com/nb-no/windows/win32/procthread/environment-variables?redirectedfrom=MSDN)
  - <a href="https://youngstone89.medium.com/setting-up-environment-variables-in-mac-os-28e5941c771c"> Set environment variables on Mac</a>

    
Note for mac users: if you are using zsh ("Z shell") and not bash, use `.zshrc` instead of `.bash_profile`


## Getting started

  - Run `npm install --force` do get all the dependencies

  - Run `npm run devstart` to work on backend

  - Run `npm run dev` to work on frontend

## Creating Docker Image and deploying on OpenShift
See [Deploy app from docker image on open shift - EBRAINS Wiki](https://wiki.ebrains.eu/bin/view/Collabs/kubernetes/openshift/deploy%20an%20app%20from%20a%20docker%20image/)

Note: 
Use the docker file present in this repository and follow the instructions above.

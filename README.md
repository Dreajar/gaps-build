# gaps-build

Build-only repository for the Gaps iOS app. The app code is private. This repo holds one GitHub Actions
workflow that checks out the app with a read-only deploy key, builds it on a Mac runner, signs it and uploads
it to TestFlight. It is public so Actions minutes are free. All credentials are encrypted repository secrets.

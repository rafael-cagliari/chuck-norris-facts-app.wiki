### Running the application

The current version of the app on the main branch is already set to run upon building on Android Studio. 

### Contributing

This project uses GitHub actions for running a Continuous Integration (CI) script upon merge request to the main branch, running among other tests gradlew in order to confirm the new code can build successfully. 


![](https://scontent.fcpq2-1.fna.fbcdn.net/v/t1.15752-9/203630585_243590170462536_7475649925032273104_n.png?_nc_cat=104&ccb=1-3&_nc_sid=ae9488&_nc_ohc=TRojv43ZitkAX-2JeUY&tn=k34XvduK_M5Fxz4y&_nc_ht=scontent.fcpq2-1.fna&oh=4d950d15b1c6f453492f3965d748fd7a&oe=60D4784B)

> In this example I am trying to merge the testing branch to the main branch. Only after passing all tests the branch should be merged.
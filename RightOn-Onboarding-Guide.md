![image](https://user-images.githubusercontent.com/53154237/105418427-216b2e00-5c0b-11eb-965a-cbac472cae54.png)
# **RightOn Environment Setup**
<!-- Table of Contents -->
## **Table of Contents**
1. [**Setting Up Local Environment**](#setting-up-local-environment)

2. [**Cloning RightOn Projects on Github**](#cloning-righton-projects-on-github)
3. [**Running the RightOn Website Locally**](#running-the-righton-website-locally)
4. [**Pushing RightOn Website Changes Into Production**](#pushing-righton-website-changes-into-production)
5. [**Running the RightOn Web App Locally**](#running-the-righton-web-app-locally)
6. [**Setting up the React Native Environment for Mobile Apps**](#setting-up-the-react-native-environment-for-mobile-apps)
7. [**Running the RightOn Mobile App Locally**](#running-the-righton-mobile-app-locally)

* ## **Setting Up Local Environment**
    1. Review this [Intro to React](https://reactjs.org/tutorial/tutorial.html#setup-for-the-tutorial) as needed and follow "Setup Option 2"

    2. Make sure you have a recent version of [Node.js](https://nodejs.org/en/) installed

    3. Once installed, run this command on your local machine 

        >npm install create-react-app -g

    4. You've installed React JS globally on your machine!
    
    5. To test the React environment, execute 
        > npm start

* ## **Cloning RightOn Projects on Github**
    1. Navigate to a pre-existing directory or create a new one where you'd like to clone the project.
    2. Use your Github account to find RightOn's repository for the project you're looking for.
    3. Copy the HTTP/SSH key by clicking "Code" on the project repository.
     ![image](https://user-images.githubusercontent.com/53154237/105418733-99d1ef00-5c0b-11eb-9ef5-a5f6d236465d.png)
    4. In the preferred directory on your machine, execute the following command:

        > git clone "https/ssh key"

        Note that "https/ssh key" is a placeholder for the actual github key of the RightOn project.
    5. You've now cloned RightOn's project from Github to your computer! Repeat steps to clone another project.
* ## **Running the RightOn Website Locally**
    1. If the React environment setup was successful, simply start the project with the following command:

        > npm start
* ## **Pushing RightOn Website Changes Into Production**
    1. Before pushing into production, make sure the main branch and dev branch are in sync and updated. Make a Github pull request to merge your changes (local branch) to the dev branch and main branch respectively. 
    2. Navigate to the main branch.
    3. Run the main branch build script for the website with the following command:

        > npm run build

        This should create a temporary **/build** directory in your local project.
    4. Navigate to your file manager where the website project is located on your computer.
    5. Visit the [RightOn AWS website](https://us-east-1.signin.aws.amazon.com/oauth?SignatureVersion=4&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAJMOATPLHVSJ563XQ&X-Amz-Date=2021-01-09T00%3A07%3A39.583Z&X-Amz-Signature=6f9e29f46c0096e80522953cdaf9e639ee9590edd8ecacd44c37228958c9e51a&X-Amz-SignedHeaders=host&client_id=arn%3Aaws%3Aiam%3A%3A015428540659%3Auser%2Fhomepage&code_challenge=dUypdaMJ0Z-bY0d6vLAumXt45G0-xa4ASpR4zX39fIs&code_challenge_method=SHA-256&redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fconsole%2Fhome%3Fstate%3DhashArgs%2523%26isauthcode%3Dtrue&response_type=code&state=hashArgs%23) and log in with your account. Navigate to the AWS S3 Bucket Service.
    ![image](https://user-images.githubusercontent.com/53154237/105418773-a6564780-5c0b-11eb-9150-f9ea8b23e48b.png)
    6. Search for the "www.rightoneducation.com" bucket
    ![image](https://user-images.githubusercontent.com/53154237/105418986-fdf4b300-5c0b-11eb-9b5c-18c036d22b5a.png)
    7. Open it and click "Upload". Drag the contents inside the build folder into the upload section. (Make sure to upload the contents of the build folder, not the build folder itself.)
<img width="682" alt="Screen Shot 2022-04-18 at 1 40 18 PM" src="https://user-images.githubusercontent.com/79948102/163849595-9025a33b-3e2a-499b-9dc7-f11d1103761e.png">
    ![image](https://user-images.githubusercontent.com/53154237/105419042-149b0a00-5c0c-11eb-87a7-68c5844f1fe7.png)
    8. Confirm your upload by doing a [hard refresh](https://fabricdigital.co.nz/blog/how-to-hard-refresh-your-browser-and-clear-cache) of the live website
    9. You've updated the live website!
* ## **Running the RightOn Web App Locally**
    1. In order to run the web app locally, ask your dev team lead for the AWS export file and add it to your **src directory**. The AWS exports file will give you access to our AWS API. Without this file, you might encounter the following error:


     > ![image](https://user-images.githubusercontent.com/53154237/106039463-2581ca80-60a7-11eb-89d8-14b74780af7d.png)
    
    2. Keeping the file outside our public repo provides an added layer of security. For further details, check in with any dev lead.
    3. Navigate to the **web/src directory** and add the provided AWS exports file. Your directory should now look like this.
    
    ![image](https://user-images.githubusercontent.com/53154237/105419536-e10caf80-5c0c-11eb-91c8-fc75e07834b3.png)

    4. You can now run the RightOn web app!
* ## **Setting up the React Native Environment for Mobile Apps**
    1. Expo CLI
        1. Expo CLI is a quick and easy environment for beginner app developers to start learning React Native.
        2. This is the first mobile app environment you can set up for React Native.
        3. Follow [Official React Native Setup](https://reactnative.dev/docs/environment-setup) to check along.
        4. Install the [Expo App](https://apps.apple.com/us/app/expo-client/id982107779) on your mobile device.
        5. You can now start your project on your computer and use your mobile device to launch the app on your computer.
  

    2. React Native CLI
        1. This is the second mobile app environment you can set up for React Native. This is also the required environment to develop RightOn’s mobile app.
        2. Follow Official React Native Setup for your Development OS (Windows, Linux, Mac) and Mobile OS (Android, IOS).
        3. In the Android Studio, for the emulator to connect properly, make sure your environmental variables use the correct paths. This can be referenced with any Android Studio setup documentation or YouTube videos.
        4. You can now start your project using React Native CLI!

* ## **Running the RightOn Mobile App Locally**
    1. As with the web app, you'll need to request the AWS exports file from one of the dev leads. For mobile app development, add it to your mobile app src directory. Both AWS exports files from the web-app and mobile app are different.

    2. Navigate to the src directory of the mobile app and add the aws-exports file. Your directory should look like this.
       
       ![image](https://user-images.githubusercontent.com/53154237/105419679-10232100-5c0d-11eb-951b-d303849b6451.png)

    3. If you are receiving errors about missing specific dependencies run the [React Native Doctor command](https://reactnative.dev/blog/2019/11/18/react-native-doctor) (After launching the Metro Bundler in your environment) and it should automatically fix such errors.

    4. If problems still persist, check with a dev lead. 

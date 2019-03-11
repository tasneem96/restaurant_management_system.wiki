<ul>
  <li><h2><b>Unit Testing Tools</b></h2>
    <ul>
      <li>Tools for mobile application</li>
      <h4><i>Robotium</h4>
       <h5>Advantages</h5>
       * With minimum knowledge of project powerful test cases can be created<br>
       * It handles multiple Android activities automatically<br>
       * It needs minimal time to create solid test cases<br>
       * Synchronize easily with Ant or Maven to run tests as part of continuous integration<br>
       * It is possible to run test cases on applications that are pre-installed<br>
       * It can get code coverage for Robotium tests<br>
       <h5>Disadvantages</h5>
        * Robotium can not handle Flash or Web components<br>
        * Handles only one application at a time<br>
        * Can not simulate clicking on soft keyboard using Robotium (need to use ‘enterText()’ to enter text into an 
          EditText field)<br>
        * Robotium Can not interact with Status Bar Notifications - ie pull down the Notification area and click on a 
          specified Notification<br>
        * Can be a bit slow, especially running on older devices<br><br>
        <h4><i> Appium</h4>
       <h5>Advantages</h5>
        * Due to the use of standard automation APIs on all platforms, we don't have to modify or recompile the app in 
          any way<br>
        * We can use any web-driver compatible language (Java, Objective-C, JavaScript) to write test case<br>
        * WE can use any testing framework<br>
        * Easy to setup on a different platform<br>
        * Supports various languages like Ruby, Java, PHP, Node, Python<br>
        * It does not require anything to be installed on the device<br>
        * We can still use Selenium Webdriver JSON wire protocol<br>
        * We don't have to re-compile mobile app on a different platform<br>
        * With the help of Java, it can be integrated with other tools<br>
       <h5>Disadvantages</h5>
       * The testing of those android that are lower than 4.2 is not allowed<br>
       * Appium has limited support for hybrid app testing<br> 
       * Itt is not possible to test the action that allows switching of applications from native to web app and from web 
         app to native<br>
       * There is no support that will allow to run Appium inspector on Microsoft windows<br>


<li><h2>UI Automator</h2></li>
<p> This tool has been recently elaborated by Google. It supports Android versions beginning from 4.1. UI Automator is able to interact with all kinds of software products for Android, including system applications. This enables UI Automator to lock and unlock a smartphone or a tablet. </p>

<h5>Advantages</h5>
       *Rapid feedback on failures.<br>
       *Early failure detection in the development cycle.<br>
       *Safer code refactoring, letting you optimize code without worrying about regressions.<br>
       *Stable development velocity, helping you minimize technical debt.<br>
<h5>Disadvantages</h5>
       *False sense of quality<br>
       *Not reliable.<br>
       *Automation is not testing<br>
<li><h2>Kobiton</h2></li>
<p>Kobiton gives users full control of real mobile devices during manual testing with support for multi-touch gestures, orientation and GPS simulations, camera and speaker control and device connection management. </p>
<h5>Advantages</h5>
       *The latest real, cloud-based devices and configurations<br>
        *Centralized testing history and data logs for increased collaboration<br>
        *Internal Device Lab Management to more effectively utilizes internal devices<br>
        *Support for Appium 1.6.4<br>
        *Simplified user experience to streamline test sessions<br>
        *Easy to try with Free Trial – no credit card required<br>

      <li>Tools for Continuous Integration for Android</li>
    </ul>
  </li>
</ul>

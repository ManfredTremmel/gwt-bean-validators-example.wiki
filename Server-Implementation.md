# Server Implementation

On server side I use spring, in this case spring boot. I want to show here some special usage depending on the GWT integration, which is primary based on the excellent work of Mrabti that can be read in his blog [Secure REST services using Spring Security](https://crazygui.wordpress.com/2014/08/29/secure-rest-services-using-spring-security/). What I've changed is to extract conversion of the data to external [converter](https://github.com/ManfredTremmel/gwt-bean-validators/blob/master/gwtp-spring-integration/src/main/java/de/knightsoftnet/gwtp/spring/server/converter/UserDetailsConverter.java), so you can use [LoggedInChecker](https://github.com/ManfredTremmel/gwt-bean-validators/blob/master/gwtp-spring-integration/src/main/java/de/knightsoftnet/gwtp/spring/server/security/LoggedInChecker.java) and [AuthSuccessHandler](https://github.com/ManfredTremmel/gwt-bean-validators/blob/master/gwtp-spring-integration/src/main/java/de/knightsoftnet/gwtp/spring/server/security/AuthSuccessHandler.java) project independend.

## Security

### CSRF/XSRF protection

The [CsrfCookieHandler](https://github.com/ManfredTremmel/gwt-bean-validators/blob/master/gwtp-spring-integration/src/main/java/de/knightsoftnet/gwtp/spring/server/security/CsrfCookieHandler.java) handles the security cookie, is included into the [WebSecurityConfig](https://github.com/ManfredTremmel/gwt-bean-validators-example/blob/master/src/main/java/de/knightsoftnet/validationexample/server/spring/WebSecurityConfig.java) additional to the csrf header filter. That's all, you needn't change anything in the rest controllers.

## Input validation

Do it the easy way, just add a @Valid annotation to the controller parameter, as you can see in the [SepaController](https://github.com/ManfredTremmel/gwt-bean-validators-example/blob/master/src/main/java/de/knightsoftnet/validationexample/server/controller/SepaController.java). The controller has nothing else to do, a global [RestErrorHandler](https://github.com/ManfredTremmel/gwt-bean-validators/blob/master/gwtp-spring-integration/src/main/java/de/knightsoftnet/gwtp/spring/server/controller/RestErrorHandler.java) catches the MethodArgumentNotValidException and pushes the validation results to the client. In the controller you can be sure the input is valid and simply work with it.
package ProjectFunctions;

import org.openqa.selenium.Keys;
import org.openqa.selenium.WebDriver;

import Locators.LoginPage;

public class Login {

	

	public static  void Loginmethod(WebDriver driver,String CardNumber,String Password,String ChallengeAnswer) throws InterruptedException
	{
		Thread.sleep(2000);
	
	LoginPage.warning(driver).click();
	Thread.sleep(2000);
	LoginPage.SignIn_Button(driver).sendKeys(Keys.ENTER);
	Thread.sleep(2000);
	//LoginPage.CardNumber(driver).sendKeys(Keys.ENTER);
	LoginPage.CardNumber(driver).sendKeys(CardNumber);
	Thread.sleep(2000);
	//LoginPage.Password(driver).sendKeys(Keys.ENTER);
	LoginPage.Password(driver).sendKeys(Password);
	Thread.sleep(2000);
	LoginPage.SignInwithCredentials(driver).click();
	Thread.sleep(2000);
	String x= driver.getPageSource();
	
	if (x.contains("Trust this device")){
	Thread.sleep(1000);
		LoginPage.SecurtyAnswer(driver).sendKeys(ChallengeAnswer);
		LoginPage.SecurtyCheckbox(driver).click();
		LoginPage.SecurtyLoginbutton(driver).click();
	};

	
		
	}

	

	

	
	
	

}

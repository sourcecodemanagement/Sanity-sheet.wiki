package Locators;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

public class LoginPage {

	public static WebElement element;
	
		public static WebElement warning(WebDriver driver) throws InterruptedException{
		WebDriverWait wdWait3 = new WebDriverWait(driver, 600);
		//Thread.sleep(10000);
      wdWait3.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//*[@class='dialogButton']")));
		
		element=driver.findElement(By.xpath("//*[@class='dialogButton']"));
			return element;
			
	}
	
	public static WebElement SignIn_Button(WebDriver driver) throws InterruptedException{
		WebDriverWait wdWait3 = new WebDriverWait(driver, 600);
        wdWait3.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//*[@class='uppercase']")));
		element=driver.findElement(By.xpath("//*[@class='uppercase']"));
		//*[contains(text(),'SIGN IN')]
		return element;
	}
	public static WebElement CardNumber(WebDriver driver){
		WebDriverWait wdWait3 = new WebDriverWait(driver, 600);
        wdWait3.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//*[@data-ana='Your card number']")));
        element=driver.findElement(By.xpath("//*[@data-ana='Your card number']"));
        
		return element;
	}
	public static WebElement Password(WebDriver driver){
		WebDriverWait wdWait3 = new WebDriverWait(driver, 600);
        wdWait3.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//*[@data-ana='Your password']")));
        element=driver.findElement(By.xpath("//*[@data-ana='Your password']"));
        return element;
		
	}
	public static WebElement SignInwithCredentials(WebDriver driver){
		WebDriverWait wdWait3 = new WebDriverWait(driver, 600);
        wdWait3.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//*[@class='uppercase']")));
        element=driver.findElement(By.xpath("//*[@class='uppercase']"));
        return element;
		
	}
		
	
	
	public static WebElement SecurtyAnswer(WebDriver driver){
		WebDriverWait wdWait3 = new WebDriverWait(driver, 600);
        wdWait3.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//*[@placeholder='Your Answer']")));
        element=driver.findElement(By.xpath("//*[@placeholder='Your Answer']"));
        return element;
		
	}
	
	public static WebElement SecurtyCheckbox(WebDriver driver){
		WebDriverWait wdWait3 = new WebDriverWait(driver, 600);
        wdWait3.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//*[@class='mat-checkbox-inner-container']")));
        element=driver.findElement(By.xpath("//*[@class='mat-checkbox-inner-container']"));
        return element;
		
	}
	
	public static WebElement SecurtyLoginbutton(WebDriver driver){
		WebDriverWait wdWait3 = new WebDriverWait(driver, 600);
        wdWait3.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//*[@class='uppercase']")));
        element=driver.findElement(By.xpath("//*[@class='uppercase']"));
        return element;
		
	}
	
	
	
	
}

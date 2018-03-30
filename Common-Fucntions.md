package Commonfunctions;

import org.testng.annotations.Test;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.DataProvider;
import org.testng.annotations.BeforeClass;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeSuite;
import org.testng.annotations.AfterSuite;

public class Common {
	String dataSheetName = null;
	String excelName = null;
	 public static WebDriver driver;
	
	
	  
  public static void  LaunchURL(WebDriver driver,String URL) {
	  driver.navigate().to(URL);
		driver.manage().window().maximize();
		
		//return driver;  
	  
  }
  


  
	  public static   WebDriver LaunchDriver()
	{
	 	
		System.setProperty("webdriver.chrome.driver","./drivers/chromedriver.exe");
		driver=new ChromeDriver();
		return driver; 
		
	 
	}

 /* @AfterMethod
  public static WebDriver Closebrowser() {
	  driver.close();
	  return driver;
  }


 /* @DataProvider
  public Object[][] dp() {
    return new Object[][] {
      new Object[] { 1, "a" },
      new Object[] { 2, "b" },
    };
  }
/* @BeforeClass
public void beforeClass() {
}

 /* @AfterClass
  public void afterClass() {
  }

  /*@BeforeTest
  public void beforeTest() {
  }

  @AfterTest
  public void afterTest() {
  }

  @BeforeSuite
  public void beforeSuite() {
  }

  @AfterSuite
  public void afterSuite() {
  }  */

}

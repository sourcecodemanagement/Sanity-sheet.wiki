
package Testcases;

import org.testng.annotations.Test;

import Commonfunctions.Common;
import Commonfunctions.Excel;
import ProjectFunctions.Login;
import jxl.read.biff.BiffException;

import org.testng.annotations.BeforeMethod;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.DataProvider;
import org.testng.annotations.BeforeClass;

import java.io.IOException;

import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeSuite;
import org.testng.annotations.AfterSuite;

public class Test1 extends Common {
	
	 String dataSheetName = null;
	    String excelName = null;

@Test(dataProvider= "sanity")//(dataProvider = "dp")
  public void testCase1(String runTest,String URL,String CardNumber, String Password, String ChallengeAnswer) throws InterruptedException {
	  Common.LaunchDriver();
	  Common.LaunchURL(driver,URL);
	  //Common.LaunchURL();
	  Login.Loginmethod(driver,CardNumber,Password,ChallengeAnswer);
	  //Condition for new system
	  //Verifying transfer
	  
	  
	  
}


@BeforeClass
public void configMethod() {

	excelName = "Sanity_data";
	dataSheetName = "data1";
	
	}	
@DataProvider(name="sanity")

public Object[][] getData(){



return Excel.getExcelData(excelName,dataSheetName); 
}








}

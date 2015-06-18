Welcome to the Hw2_chicago_data_challenge wiki!

**Objective**: To verify if the grocery stores in Chicago have undergone food inspections.To find the grocery stores that have failed food inspections. To find if the same grocery stores that have failed food inspections also have building violations. To observe details like the grocery stores that have not undergone any inspections.  

**Data Used**:  
 
1.Grocery Stores 2013--https://data.cityofchicago.org/Community-Economic-Development/Grocery-Stores-2013/53t8-wyrc  

2.Food Inspections---https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5  

3.Building Violations---https://data.cityofchicago.org/Buildings/Building-Violations/22u3-xenr  

**Programming Language used** : C#  
**Solution Environment** : Visual Studio Ultimate 2013  
**Testing Framework used** : Nunit Framework  

**Approach**:  
1.Parsed the Grocery Stores CSV file and stored the values of grocery store names, license ID in an array of structure.  
2.Parsed the Food Inspection CSV file and stored the values of inspection status for the only grocery stores of the year 2013 in an array of structure.  
3.Parsed the building Inspection CSV file and store the values of building address and building violations.  
4. Compared the License ID in the grocery stores with the food Inspection to check for FAILED inspections in the year 2013.  
5.Entries not found in Food Inspections, are termed as Not Inspected.  
6.Compared the Failed entries address with building violations to check for building violations.  
7.Compared the Not inspected entries with building violations to check for building violations.  
8.In the final database checked for multiple entries with different dates to consider only latest cases.  
9.Displayed options to the user to see the different types of records that the user wishes to see.  
10.Displayed the selected records to the user.  

**Nunit Test**  
Nunit Framework is used with project for testing the modules by adding reference to Nunit dll. Test cases have been added to test every module used for parsing the data and populating the results. The test files are stored in the testData folder. A separate file has been created to test every case.  

**Unit Test 1**:Checks if the file in the given path is valid. File not Found Exception is thrown when the test fails.
**Unit Test 2** :Checks if the file in the given path is empty. If it is empty the test is failed and message is displayed.  
**Unit Test 3** :Checks if the grocery file in the given path is getting parsed. Test passes if the condition in assert matches, else the test fails.The license ID in the given file is compared with the expected license ID.   
**Unit Test 4** :Checks if the Food Inspection file in the given path is getting parsed. Test passes if the condition in assert matches, else the test fails. The license ID in the given file is compared with the expected license ID.  
**Unit Test 5** :Checks if the data in food inspection is for "grocery" stores and for the year 2013 
Test passes if the condition in assert matches, else the test fails. The data in the given file is not grocery store and hence the test has been deliberately failed.  
**Unit Test 6** : Checks if the data in food inspection is for grocery stores and for the year 2013 
Test passes if the condition in assert matches, else the test fails. The data in the given file is not for the year 2013 and hence the test has been deliberately failed.  
**Unit Test 7**:Checks if the data in food inspection is for grocery stores and for the year 2013.
Test passes if the condition in assert matches, else the test fails. The data in the file is not for the year 2013 and it is not grocery store and hence the test has been deliberately failed.    
**Unit Test 8** : Checks if the building violations file in the given path is getting parsed. 
Test passes if the condition in assert matches, else the test fails. The address in the given file is same as that in the assert condition. Hence the test passes.  
**Unit Test 9** :Checks if the data in grocery store is correlated with data in food inspection and building violations .Test passes if the condition in assert matches, else the test fails. The data in the final analysis has an expected License ID. The correlation of the store with expected license ID is done with food and building data. Hence the test passes.  
**Unit Test 10** :Checks if the data in grocery store is correlated with data in food inspection and building violations. This test will check for multiple entries having different inspection dates and will consider the latest record.The correlation of the store with latest inspection is done with food and building data.  
**Unit Test 11** : To check if the data in grocery store is correlated with data in food inspection and building violations.This test will check that the final database does not have any records of the stores that have passed the food inspection. Hence they will not be populated in the final database. This test will pass since the data is NULL.
        
    
        


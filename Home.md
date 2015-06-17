Welcome to the Hw2_chicago_data_challenge wiki!

**Objective**: To verify if the grocery stores in Chicago have food inspections.To find the grocery stores that have failed food inspections. To find if the same grocery stores that have failed food inspections also have building violations. To observe details like the grocery stores that have not undergone any inspections.  

**Data Used**:  
 
1.Grocery Stores 2013--https://data.cityofchicago.org/Community-Economic-Development/Grocery-Stores-2013/53t8-wyrc  

2.Food Inspections---https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5  

3.Building Violations---https://data.cityofchicago.org/Buildings/Building-Violations/22u3-xenr  

**Programming Language used** : C#  
**Solution Environment** : Visual Studio Ultimate 2013  
**Testing Framework used** : Nunit Framework  

**Approach **:
1.Parsed the Grocery Stores CSV file and stored the values of grocery store names, license ID in an array of structure.
2.Parsed the Food Inspection CSV file and stored the values of only grocery stores for the year 2013 in an array of structure.
3.Parsed the building Inspection CSV file and store the values of building address and building violations.
4. Compared the License ID in the grocery stores with the food Inspection to check for FAILED inspections in the year 2013.
5.Entries not found in Food Inspections, are termed as Not Inspected.
6.Compared the Failed entries address with building violations to check for building violations.
7.Compared the Not inspected entries with building violations to check for building violations.
8. In the final database checked for multiple entries with different dates to consider only latest cases.



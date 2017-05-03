## OpenCover and ReportGenerator

We used theese tools to measure the coverage of the tests which were already in the UnitTests.cs file

### How to check the code coverage of the tests using OpenCover and ReportGenerator

You can easily measure the code coverage of the tests by navigating to "UnitTests/bin/Debug/"  
First, you have to create a batch file, which will be used by the next command. The batch file is called **Tests.bat** and contains the following command:  

`..\..\..\packages\NUnit.ConsoleRunner.3.6.1\tools\nunit3-console.exe UnitTests.dll`

After that, open a console here and type the following commands:  
This command runs the tests and create a file named "reports.xml", where the details of the code coverage is written:  

`..\..\..\packages\OpenCover.4.6.519\tools\OpenCover.Console.exe -target:Tests.bat -register:user -filter:+[EmailValidation]*`  

This command converts the xml file to html format, and creates a local website, where you can see the results more confortable:  

`..\..\..\packages\ReportGenerator.2.5.7\tools\ReportGenerator.exe -reports:results.xml -targetdir:coverage`

## The result of OpenCover  

### Pictures from the html file created by ReportGenerator  

![](http://i67.tinypic.com/a14w9k.png)
![](http://i63.tinypic.com/28h38ra.png)

### Theese are the uncovered areas of the code  

- EmailAttribute.cs
	- no argument constructor is never tested (line: 51)  
	- IsValid method's exception thrown part when "validationContext == null" condition happens (line: 86)  
	- IsValid method's return part when "value == null" condition happens (line: 90)  
- EmailValidator.cs  
	- SkipDomain method's last condition when "!allowTopLevelDomains" condition happens (line: 96)  
	- SkipQuoted method's return part in the while cycle when "text[index] >= 128 && !allowInternational" condition happens (line: 111)  
	- SkipQuoted method's return part when "index >= text.Length || text[index] != '"'" condition happens (line: 126)  
	- SkipIPv6Literal method's break part in the outer cycle when "index >= text.Length" condition happens (line: 198)  
	- SkipIPv6Literal method's break part in the outer cycle when "!SkipIPv4Literal (text, ref index)" condition happens (line: 205)  
	- SkipIPv6Literal method's break part in the outer cycle when "count > 2" condition happens (line: 223)  
	- SkipIPv6Literal method's break part in the outer cycle when "count == 2" condition happens (line: 227)  
	- SkipIPv6Literal method's break part in the outer cycle when "colons < 2" condition happens (line: 237)  
	- Validate method's return part when "index + 8 >= email.Length" condition happens (line: 301)  
	- "bool Validate(string email)" method is never tested (line: 335)  
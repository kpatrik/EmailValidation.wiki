## OpenCover and ReportGenerator

We used theese tools to measure the coverage of the tests which were already in the UnitTests.cs file

Theese are the uncovered parts of the code based on the result of the measuring:

![](http://i67.tinypic.com/a14w9k.png)
![](http://i63.tinypic.com/28h38ra.png)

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

After that, we could start expanding the testlist.
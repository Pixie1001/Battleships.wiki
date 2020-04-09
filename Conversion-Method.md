The conversion of the codebase from VB to C# will be done using the site Telerik Code Converted at https://converter.telerik.com/. When using the site, keep in mind the following errors/inefficiencies that might need to be manually corrected after using the tool to convert a file. *(Feel free to collate any additional issues as they are discovered)*

* **Static Const -> Static:** All static variables are also constant in C#, causing an error to occur that the programmed seems to miss. The const keyword should be removed from these variable names to resolve the issue.

* **& -> && / | -> ||:** The ‘And’ keyword in VB is converted to & instead of &&, which does not operate in Booleans and can apparently cause a program to run much slower. All instances of & will need to be manually replaced by &&. The same thing seems to occur with the Or keyword, which should read || when converted, instead of |.

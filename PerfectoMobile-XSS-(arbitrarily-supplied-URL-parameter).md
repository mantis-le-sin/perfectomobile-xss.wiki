CVE-2017-6806

> [Vendor of Product]
> Perfectomobile

> [Vulnerability Type]
> Cross Site Scripting (XSS)

> [Vendor of Product]
> Perfectomobile

> Perfectomobile has been found vulnerable to Cross Site Scripting. The
> user input on login page "/np-cas/login" is not validated at it
> should be. The name of an arbitrarily supplied URL parameter is copied
> into the value of an HTML tag attribute which is encapsulated in
> double quotation marks. The payload
> ">= < svg/onload=alert("glielhobuttato")> was submitted in the name of
> an arbitrarily supplied URL parameter. This input was echoed
> unmodified in the application's response. This has been tested for
> webapplication hosted as company.perfectomobile.com and
> perfectomobile.company.com.
> 
> FIX: contact the vendor.

> [Discoverer]
> domenico curigliano (mantis le sin)
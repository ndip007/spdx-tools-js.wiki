# Project Description:

The JavaScript Library will be inspired by the work that has been done already on the Python and/or Java libraries. The implementation would most comprise of porting existing design and code implementation of the Python and/or Java libraries.

# Deliverables/Targets

* Minimal set of deliverables
Deliver a fully supported JavaScript library for ​parsing, validating and creating SPDX documents-SPDX JavaScript library that support the SPDX v2.1 document specification(Document Creation Information, Package Information, File Information, Snippet Information, Other Licensing Information, Relationships, Annotations)

* Additional ‘if time allows’ deliverables (optional)
Add full support for complex license expressions

# Accomplishments:

* Create the node project with the following characteristics
- node version 8.10.0
- npm version 6.10.3
- Javascript ES6

* I then added Babel as transpiler and indicated that transpiled files should go to a "public" folder.

* Inorder to transpile files, the command needed is:
`npm run build`

* Inorder to execute the project, the command needed is:
`npm run start`

* I then started by writing out the javascript equivalent of python files in the tools-python repo. I wrote the javascript equivalent of the following files:
1. ./index.js
1. ./spdx
1. ./spdx/checksum.js
1. ./spdx/parsers
1. ./spdx/parsers/validations.js
1. ./spdx/parsers/lexers
1. ./spdx/parsers/lexers/tagvalue.js
1. ./spdx/parsers/builderexceptions.js
1. ./spdx/parsers/tagvalue.js
1. ./spdx/parsers/loggers.js
1. ./spdx/parsers/tagvaluebuilders.js
1. ./spdx/tv_to_rdf.js
1. ./spdx/review.js
1. ./spdx/file.js
1. ./spdx/writers
1. ./spdx/writers/tagvalue.js
1. ./spdx/document.js
1. ./spdx/version.js
1. ./spdx/package.js
1. ./spdx/licenses.json
1. ./spdx/creationinfo.js
1. ./spdx/config.js
1. ./spdx/utils.js
1. ./spdx/annotation.js

* I then proceeded by making some corrections of compilation, syntax and semantic errors on those files

* Then I wrote down code to create an empty spdx document with our tool, and its content was as below:

`# Document Information `

`SPDXVersion: [object Object] `
`DataLicense: undefined `
`DocumentName: undefined `
`SPDXID: SPDXRef-DOCUMENT `
`DocumentNamespace: undefined `
`DocumentComment: <text>notice</text> `


`# Creation Info `

`Creator: Tool: SPDX JS 1.0 `
`Created: 2019-08-22T14:28:37.267Z `
`CreatorComment: <text>undefined</text> `


`# Package `

`PackageName: spdx-tools-js `
`PackageDownloadLocation: NOASSERTION `
`PackageVerificationCode:  `
`PackageLicenseDeclared: NOASSERTION `
`PackageLicenseConcluded: NOASSERTION `
`PackageCopyrightText: Copyright `


`# File `

`FileName: File name `
`SPDXID:  `
`FileChecksum: SHA1:  `
`LicenseConcluded: NOASSERTION `
`LicenseInfoInFile: spdx license `
`LicenseInfoInFile: NOASSERTION `
`FileCopyrightText: NOASSERTION `


`# Extracted Licenses `

`LicenseID: undefined `
`ExtractedText: <text>undefined</text> `


`# Document Information `

`SPDXVersion: SPDX-2.1 `
`DataLicense: undefined `
`DocumentName: undefined `
`DocumentNamespace: undefined `
`SPDXID: SPDXRef-DOCUMENT `
`DocumentComment: <text>notice</text> `


`# Creation Info `

`Creator: Tool: SPDX JS 1.0 `
`CreatorComment: <text>undefined</text> `
`Created: 2019-08-22T14:29:17.986Z `


`# Package `

`PackageName: spdx-tools-js `
`PackageDownloadLocation: NOASSERTION `
`PackageVerificationCode:  `
`PackageLicenseDeclared: NOASSERTION `
`PackageLicenseConcluded: NOASSERTION `
`PackageCopyrightText: Copyright `


`# File `

`FileName: File name `
`SPDXID:  `
`FileChecksum: SHA1:  `
`LicenseConcluded: NOASSERTION `
`LicenseInfoInFile: spdx license `
`LicenseInfoInFile: NOASSERTION `
`FileCopyrightText: NOASSERTION `


`# Extracted Licenses `

`LicenseID: undefined `
`ExtractedText: <text>undefined</text>`

# How to use:

* Create a virtualenv for the project
* Activate the virtualenv
* Clone the project in the virtualenv
* Install node modules:
`npm install`
* Build the project:
`npm run build`
* Use
The project is now fit for use in any of your javascript apps.
For now, I left the command `npm run start` to create an spdx tv document

# Current work:
* I am now testing the validation of the spdx document created.

# Future work:
* RDF document tests and corrections
* SPDX document writing tests and corrections
* SPDX viewer tests and corrections





# Instructions for IETF Software Development Contractors

''' This page is incomplete, and until this annotation is removed, should
be considered only a place to jot down notes on instructions'''

## Reporting

 * Weekly reports are required.  A report template will be sent out each
   Friday.  Please fill in and return even if nothing has happened.

## Repository Commits

## Required Files

 * *INSTALL*: Installation instructions for end usesrs
 * *BUILD*: How to build a release, for developers
 * *README*: Description of the project, like 'Introduction' in a draft
 * *LICENCE*: The license prescribed by the IETF Trustees in the latest
   Trust Legal Provisions document at http://trustee.ietf.org/license-info.
   The current license as of 23 Nov. 2011 is reproduced below under
   *[#CurrentLicense Current Licence]* for ease of reference, but the
   license to be used is at all times that prescribed by the IETF Trust,
   with the removal of the words 'and the persons identified as authors of
   the code' when the code has been produced as Work for Hire.
 * *changelog*: A file at the top of the code tree for each separately
   distributable part of the project.  Normally there are only one, but if
   the project contains for instance separate CLI and GUI parts, they would
   have separate *changelog* files.  This file should be in the
   [debian changelog format](http://www.debian.org/doc/debian-policy/ch-source.html#s-dpkgchangelog)
 * A debian *control* file is desired, also in cases where the package is not
   directly intended for debian packaging.  Content from this file is used
   to automatically build some of the tools description pages at tools.ietf.org.
   See the [debian control file description](http://www.debian.org/doc/debian-policy/ap-pkg-controlfields.html)

## Current License

This is the Simplified BSD Licence:

```
Copyright (c) <insert year> IETF Trust. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

 * Redistributions of source code must retain the above copyright notice, this
 list of conditions and the following disclaimer.

 * Redistributions in binary form must reproduce the above copyright notice,
 this list of conditions and the following disclaimer in the documentation
 and/or other materials provided with the distribution.

 * Neither the name of Internet Society, IETF or IETF Trust, nor the names of
 specific contributors, may be used to endorse or promote products derived
 from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS “AS IS”
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

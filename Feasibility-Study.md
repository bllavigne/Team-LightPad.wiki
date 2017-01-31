## Technical Content
### Software Architecture / Organization
#### Amazon Alexa Skills Kit / Amazon Web Service
They have 3 total files that need to be created that can create a simple app that you can ask questions, and get a response back. These files just need to be uploaded / manually typed in and can be in total < 50 lines.
#### LightPad Cloud / Switch
Unknown: API / Cloud service is not completed yet by LightPad.
### Rationale
For the Amazon Alexa Skills Kit and the Web Service, Amazon provides an already well defined and organized structure. There is also a lot of documentation we can use to help us make more complex skills. 
### Languages / Frameworks / API
Very simple interface that requires little programming from Amazon
* JavaScript for Amazon Web Service Lambda Function running in Node.js environment
Unknown complexity for LightPad
* Future LightPad Cloud API

### Other
* No UI
* No DataStorage

### Test Plan
* Continue Testing Amazon Skills Kit until Lightpad Cloud API becomes available.

## Team Consideration
### Division of Labor
#### Brandon
* Integration Model for Amazon Skills Kit
  * Intent Schema
  * Sample Utterances

#### Brian
* AWS and LightPad Cloud integration
* Assist with Lamba Function until LightPad Cloud integration comes online

#### Curtis
* Amazon Web Service Lambda Function
  * Handle configuration of new function
  * Help develop code for function

## Sprint Planning
### Sprint One
#### Deliverables
* Sample of asking Alexa a sample LightPad command
* Receive the correct response with a Lambda function based on command
* Some sort of API call to LightPad Cloud

## Feasibility Presentation Link
[Google Slide](https://docs.google.com/document/d/1wWK4xchDhX6mdkTlF52siausXzkcadSE4K0YiswRnB0/edit?usp=sharing)
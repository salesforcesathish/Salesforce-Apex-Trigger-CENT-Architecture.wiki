                                                     # **CenT Architecture**


Table of Contents

[1\. Introduction 3](#1-introduction-)

[2\. CenT Architecture 3](#2-cent-architecture-)

> [2.1 Layers and Components 4](#21-layers-and-components-)

> > [2.1.1. Central Control Layer 4](#-211-central-control-layer-)

> > [2.1.2. Event Handler Layer Object and Trigger Specific 4](#212-event-handler-layer-object-and-trigger-specific-)

> > [2.1.3. Business Logic Layer 5](#213-business-logic-layer)

> [2.2. Flow Explained with an Example 5](#22-flow-explained-with-an-example)

[3\. Walkthrough 6](#3-walkthrough)

> > [3.1. Creating a trigger which conforms to CenT architecture 6](#-31-creating-a-trigger-which-conforms-to-cent-architecture)

> > [3.2. Associate / add logic to achieve the requirement 6](#32-associate--add-logic-to-achieve-the-requirement)

> > [3.3. Modify the existing logic 7](#33-modify-the-existing-logic)

> > [3.4. Remove the functionality 7](#34--remove-the-functionality)

[4\. OOB Features 7](#4-oob-features)

> [4.1. Programmatically control trigger execution 7](#41-programmatically-control-trigger-execution)

> [4.2. Programmatically control method execution 8](#42-programmatically-control-method-execution)

> [4.3. Custom metadata to control trigger and method execution 8](#43-custom-metadata-to-control-trigger-and-method-execution)

# 1. Introduction

This is a technical document on **Cen**tralized **T**rigger Architecture now onwards referred as CenT architecture. CenT architecture is designed to reduce multiple limitations of SFDC, especially around the triggers. It adheres, and in fact it also forces developers to adhere to best practices of triggers. Following are few advantages of using this architecture.

- It conforms to triggers best practices.
- Ensures consistency across the org.
- Utilizes the power of advanced concepts of OOPS.
- It clearly separates business logic from trigger context and makes it reusable.
- It provides abstract view of all different business requirements implemented on an object.
- It helps to reduce the governor limits consumption.
- Ease the maintenance even when code base gets larger and larger.
- Execution is controlled from a centralized place.

This document explains

- CenT architecture which is identified as a solution for various problems.
- Explains how a developer can create or modify triggers using CenT architecture.
- Features which come with CenT architecture as OOB.

# 2. CenT Architecture

<img width="498" height="413" alt="image" src="https://github.com/user-attachments/assets/7ba5f40d-1377-46d3-a78c-69cf4e2be36e" />


Below diagram shows how multiple triggers in CenT architecture looks like

<img width="484" height="228" alt="image" src="https://github.com/user-attachments/assets/0fb6b989-4e8c-425b-81e8-020f826a0eac" />


## 2.1 Layers and Components

### 2.1.1. Central Control Layer

Central Control Layer acts as a centralized control point for all the triggers which uses this CenT architecture. Since

It is a base layer, and always control is transferred to this layer from all the triggers, you will be able to control the

execution from this layer. This layer is best suitable for introducing logic which you think is common for all the

triggers for example.

- On/Off switch for the trigger execution.
- Recursion control for triggers.

As the name states it is centralized, generic and already developed. You do not need to update

component of this layer when you write new trigger or modify the existing triggers.

#### 1) Apex Execution Controller

ApexExecutionController has static members which are used to control the Apex execution. Now you can control

Trigger and method execution using custom metadata called "**Apex Execution Controller**" as well as programmatically with the help of this class.

#### 2) Trigger Handler

TriggerHandler is a virtual base class which has methods to validate the current execution of a trigger and then

delegate the controls to corresponding event handler methods in &lt;<Object&gt;>TriggerHandler derived class.

Two main methods in this class,

- run () This method calls skipExecution() method to decide whether current execution is valid or not. If the current execution is valid, then calls the corresponding overridden event handler in &lt;<Object&gt;>TriggerHandler derived class.
- skipExecution() Has logics to validate the execution of the trigger.

#### 3) Record Selector

RecordSelector is an interface; it has declaration for few methods which needs to be defined in the derived classes

for its own record selection process.

### 2.1.2. Event Handler Layer Object and Trigger Specific

Components in this Event Handler Layer needs to be created for each object. Since it is tightly coupled with the triggers, you can access trigger context variables here. Remember that you cannot have actual business logic in this layer. This layer enforces the separation of business logic from the actual trigger and make sure methods written in the business logic layer is reusable.

#### 1) &lt;<Object&gt;> Trigger

This is actual trigger where we will define all the desired events. All the triggers in CenT architecture are going to

have 1 line which will call run () method of the TriggerHandler virtual base class via &lt;<Object&gt;>TriggerHandler class

#### 2) &lt;<Object&gt;> TriggerHandler

This is the class which will give you the abstract view of all the functionalities implemented on an object. This object

specific trigger handler class extends from TriggerHandler virtual base class. Intended event handler methods will be

overridden in this class and it gets control from run () method of TriggerHandler base class based on the current

trigger context. Note that before calling any of the event specific methods i.e. onBeforeInsert(), onBeforeUpdate(),

run () method will first call the getRecordSelector() of the &lt;<Object&gt;>RecordSelector to segregate the records.

Segregated records will be available in &lt;<Object&gt;>TriggerHandler so that event handler methods can utilize it

and call corresponding business logic classes.

#### 3) &lt;<Object&gt;> Record Selector

This class centralizes the record selection process for an object. It has generic iterator method which iterates

the records and segregates them to apply different business logic. This is the right place to have generic

and simple record selection process. If the record selection criteria are complex, then it is suggested

to have it in the actual business logic class itself. Scope of this class is mostly within the

&lt;<Object&gt;>TriggerHandler class.

### 2.1.3. Business Logic Layer

This layer has the actual business logic to achieve business requirements. CenT architecture ensures the code

reusability by isolating actual business logic into this layer. Number of classes in this layer for a given object

may vary based on the requirements and implementation. Below are few guidelines for better maintenance of a code.

#### 1) &lt;<Object&gt;>Validator

This business logic class holds methods for validating the given records for that object. All the validation related methods for an object should be kept in this class. This class is mostly called from before handler methods of the corresponding object trigger handler class.

#### 2) <>FieldPopulator

It is common requirement to populate fields based on some criteria during the before trigger context. This class

holds methods related to simple field population logic. This class is mostly called from before handler methods.

#### 3) <>Utilities

Relatively simple and reusable methods can be placed in this class. We should avoid making this class big since it

will create more dependency across the developers. This class is mostly called from after handler methods.

#### 4) Implementation Specific Business Logic Classes

We can have 'n' number of business logic classes based on the requirements. It is advisable to have a separate

class for logic which can be logically divided. Similar business functions can be grouped in a same class.

## 2.2. Flow Explained with an Example

Let us assume that you have already implemented CenT architecture on your Contact object and you are trying to

Create a new Contact record. Below would be the flow of execution,

(Steps are marked in CenT Architecture diagram)

1. Execution starts with ContactTrigger. It calls run () method of TriggerHandler base class via ContactTriggerHandler i.e. (new ContactTriggerHandler()).run();
2. run() method calls skipExecution() method (Step 3) to check whether current execution is valid or not.

If it is valid then it delegates, the control to getRecordSelector() for record selection process (Step 4).

Once record selection is completed, it calls corresponding event handler methods based on the trigger

event (Step 6).

3. skipExecution() method has series of condition checks to validate the execution.

- If answer to any of Whether TriggerHandler is called outside of a trigger context?
- Whether trigger execution for all the objects is programmatically set to skipped?
- Whether trigger execution for Contact object is set to be skipped for current user via custom metadata.

4. getRecordSelector() method creates instance of ContactRecordSelector.
5. Constructor of ContactRecordSelector calls selectRecords() method to iterate trigger context contacts and segregate them into different collections.
6. onBeforeInsert() method is called from run () method after record selection process is completed. Since record selection.
7. Process is already completed, ContactTriggerHandler will have collections which are ready to apply business logic.

# 3. Walkthrough

This section explains how developers can create a trigger using CenT architecture and how they can add or modify

the code in this architecture. For this walkthrough, let us assume that you need to create a trigger on Contact object

to achieve below requirements,

- Automatically populate below fields when lead is converted as a contact.
  - Contact_Role_\_c to Billing
- Primary_Contact_\_c & PrimaryBilling_\_c set to true
- Validate whether contact is having at least 1 contact detail i.e. either Phone / Email.

## 3.1. Creating a trigger which conforms to CenT architecture

- **Step 1**: Create a RecordSelector class for contact object which implements "Contact Record Selector"
  - RecordSelector interface.
- **Step 2**: Create a TriggerHandler class for contact object ContactTriggerHandler which extends TriggerHandler
  - - base class.
  - **NOTE**: It is not necessary to override an event if it is not used. For your requirement, you only need to override onBeforeInsert() and onBeforeUpdate().
- **Step 3**: Create a Trigger for Contact object (ContactTrigger)

## 3.2. Associate / add logic to achieve the requirement

#### 1) Requirement 1

- Automatically populate fields when lead is converted as a contact.
  - Contact_Role_\_c
  - Primary_Contact_\_c & PrimaryBilling_\_c set to true
- **Step 1**: Create a business logic class and methods to achieve the requirement. Let us assume that

field Con_Lead_Converted_\_c on Contact object will be set to true when lead is converted;

we will use it as record selection criteria to identify the contacts which are created as part of

Lead conversion.

- **Step 2**: Update ContactRecordSelector class to select the records to apply business logic.
- **Step 3**: Decide the trigger event which is applicable for our current requirement and add code in

ContactTriggerHandler class to call the business logic.

**Example**:

**NOTE:** Since it is most common requirement to populate fields in before insert and before update, it is

recommended to use generic method called populateFieldsOnBeforeInsertUpdate() in ContactFieldPopulator

and utilize it rather than creating new business logic methods for each and every requirement.

#### 2) Requirement 2

Validate whether contact is having at least 1 contact detail i.e. either Phone / Email.

- **Step 1**: Create a business logic class and methods to achieve the requirement.
- **Step 2**: It is not always good idea to use RecordSelector, there are scenarios where we can ignore it.

In this specific requirement, if we try to use RecordSelector then validateContactDetails()

method will not have any logic other than adding errors to all the contacts which are passed to

this method which might not be a good idea. So, no need to update ContactRecordSelector for

this requirement.

- **Step 3**: Decide the trigger event which is applicable for the requirement and add code in

ContactTriggerHandler class to call the business logic.

## 3.3. Modify the existing logic

Modifying the logics in the trigger is straight forward,

- **Step 1**: Analyse and decide whether you need to update the record select criteria / modify the core

Business logic.

- **Step 2**: If you wanted to update record selection criteria then, update the criteria inside getRecords() of

&lt;<Object&gt;>RecordSelector class. If you wanted to update core business logic itself, then find

the business logic class and method and then proceed with your changes.

## 3.4. Remove the functionality

Follow the below steps to remove a functionality.

- **Step 1**: Identify the one liner in &lt;<Object&gt;>TriggerHandler class which is calling the business logic class

and delete it.

- **Step 2**: If code deleted in the above step used any variables from &lt;<Object&gt;>RecordSelector and that

Variable is not used in any other places, then delete all the lines where that variable is declared and

assigned in the &lt;<Object&gt;> RecordSelector.

- **Step 3**: Navigate to the business logic class and delete the method.
- **Step 4**: Do not forget to delete the references of the test classes as well.

# 4. OOB Features

This section covers the features introduced as a part of this CenT architecture. ApexExecutionController class contains

members which are used to control the trigger and method execution programmatically or using custom metadata.

## 4.1. Programmatically control trigger execution

If you want to skip Contact trigger when you explicitly update contacts from developer console / account trigger or

some batch class, then simply set the programmatic skip for Contact object by

calling ApexExecutionController.addSkip( ). This will make sure that Contact trigger is not executed within this context

until we reset it by calling ApexExecutionController.removeSkip( ) or ApexExecutionController.removeAllSkip().

**Example**:

**NOTE:** To skip or un-skip the trigger for an object, you need to pass API name of that object as a parameter

to addSkip() or removeSkip() methods.

## 4.2. Programmatically control method execution

Methods addSkip() and removeSkip() are also used to control the execution of apex methods. To control method

execution, you need to supply method identifier name as a parameter. Let us take the same example as above. You are

trying to update contacts from developer console / account trigger / batch class. You wanted to execute few logics in

contact trigger at the same time you need to skip validation related logic alone. Solution is simple, find validation

related methods in contact trigger and pass it to the addSkip() method.

**Example**:

## 4.3. Custom metadata to control trigger and method execution

Custom metadata "Apex Execution Controller" is used to control the trigger or apex method execution.

Below are the fields in this custom metadata and it purpose.

| **Field Name**     | **Description / Purpose**                                                                                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name               | Specifies the API name of the object or APEX method name for which we are going to configure execution.                                                                                                                   |
| Skip for All Users | If this is checked, specified object trigger or APEX method will be skipped<br><br>for all the users.                                                                                                                     |
| Users to Skip      | Specified trigger or APEX method will be skipped for specified users. Use<br><br>semi colon or comma separated User Ids to skip for multiple users.<br><br>**Example**: 15DigitUsErID01; 15DigitUsErID02; 15DigitUsErID03 |

For example, let us consider following 2 requirements.

1. You wanted to skip contact trigger while data loading millions of contacts.
   - **Solution**: Add an entry in "Apex Execution Controller" custom metadata with API name of the

contact object "Contact" and specify 15-digit user id of the data load user in the "Users to

Skip" field.

2. You wanted to skip contact validation related logic for integration user but still other logics in the contact trigger

Should run.

- **Solution**: Add an entry in "Apex Execution Controller" custom metadata with API name of the

contact object "Contact" and specify 15-digit user id of the data load user in the "Users to

Skip" field.
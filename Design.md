The KiCsa application design is important because it is a major [[technical requirement of the project.

Choose the view you want of the KiCsa design :

* Architecture
* Use case view
* Static view
* Process view
* [Deployment view](Deployment)

## Architecture
The KiCsa architecture is typically a 3-tier architecture, with :

1. a Web client
1. an application server layer, splitted in
  * presentation layer : Web logic control, dynamic page build
  * service layer : actions on business objects
  * business layer : persistent on non persistent business objects
  * integration layer : glue between memory data and data persisted in the KiCsa repository
1. a data repository

|               | API  | Version | Comment                                                    |
| ------------- | ---- | ------- | ---------------------------------------------------------- |
| Platform	| J2EE | 1.2	 | Not going beyond because WAS 4.03 support is a requirement |
| Persistence	| JDBC | 2.0	 | Java DataBase Connectivity including DataSource            |
|               | JDO  | 1.0	 | Java Data Objects standard                                 |
| Transactions	| JTA  | 1.0	 | UserTransaction                                            |

## Use-case view
This section describes use cases realizations.

### Skill tree navigation

[[https://github.com/Javarome/kicsa/raw/master/doc/web/SkillSelection.gif|alt=Skill selection]]

## Static view
### Subsystems
[[https://github.com/Javarome/kicsa/raw/master/doc/web/Subsystems.png|alt=Subsystems]]

### Presentation
#### Skill control
[[https://github.com/Javarome/kicsa/raw/master/doc/web/SkillActions.png|alt=Skill actions]]

### Service
#### Skill services
[[https://github.com/Javarome/kicsa/raw/master/doc/web/SkillServices.png|alt=Skill services]]

#### Administration services
[[https://github.com/Javarome/kicsa/raw/master/doc/web/AdminServices.png|alt=Administration services]]

### Business
[[https://github.com/Javarome/kicsa/raw/master/doc/web/Business.png|alt=Business]]

#### Skill-related business objects
[[https://github.com/Javarome/kicsa/raw/master/doc/web/SkillBusiness.png|alt=Skill business]]

This way a skill network can be builded like this :

[[https://github.com/Javarome/kicsa/raw/master/doc/web/SkillInstances.png|alt=Skill instances]]

#### Skill tree view
Providing a tree view of the skill network.

[[https://github.com/Javarome/kicsa/raw/master/doc/web/SkillTreeBusiness.png|alt=Skill tree business]]

#### Employee business objects
[[https://github.com/Javarome/kicsa/raw/master/doc/web/EmployeeBusiness.png|alt=Employee business]]

### Integration

#### Skill data integration
[[https://github.com/Javarome/kicsa/raw/master/doc/web/SkillIntegration.png|alt=Skill integration]]

#### Employee data integration
[[https://github.com/Javarome/kicsa/raw/master/doc/web/EmployeeIntegration.png|alt=Employee integration]]

### Common layer

#### Preferences API
J2SE 1.4 Preferences API built for J2SE versions prior to 1.4.

[[https://github.com/Javarome/kicsa/raw/master/doc/web/Preferences.png|alt=Preferences]]

## Patterns
KiCsa use a number of patterns to solve common problems :

KiCsa design patterns	Version	Alpha	Comment
Release	1
Fixpack	 
Couche	Pattern	Maintenance	 
DP	DAO	 	com.orange.kicsa.integration.util. JDBCDAO	Encapsulate data access
Abstract factory	 	com.orange.kicsa.integration. AbstractDAOFactory	Parameterizable set of implementations
Facade	 	kicsa.service.ability	Reduce complexity and provide low coupling
MVC	 	Struts	Struts' MVC2 architectural pattern
Commande	 	Struts action
Workflow	initiation	 	rights	 
action	 	duties	 
# ArtOfTest.Common Namespace


Namespace for the common set of functions and API's that are used by all ArtOfTest products.

## Classes



 |Class |Description |
--- |--- |--- |
![Public class](/icons/pubclass.gif) |[AddProjectReference](t_artoftest_common_addprojectreference) |Indicates to the designer to add a reference to this assembly when generating a code behind file. |
![Public class](/icons/pubclass.gif) |[BaseTreeBuilder&lt;T&gt;](t_artoftest_common_basetreebuilder_1) |This class builds the a strongly-typed markup elements tree. |
![Public class](/icons/pubclass.gif) |[CompareUtils](t_artoftest_common_compareutils) |Class to provide the most commonly used comparison types the framework can incorporate into a test. |
![Public class](/icons/pubclass.gif) |[DateTimeFormatHelper](t_artoftest_common_datetimeformathelper) | |
![Public class](/icons/pubclass.gif) |[DispatcherFactory](t_artoftest_common_dispatcherfactory) |Provides common dispatchers. |
![Public class](/icons/pubclass.gif) |[FindClause](t_artoftest_common_findclause) |Represents an atomic search expression i.e foo=~bar |
![Public class](/icons/pubclass.gif) |[FindExpression&lt;T&gt;](t_artoftest_common_findexpression_1) |Holds the definition of a Find Expression. |
![Public class](/icons/pubclass.gif) |[FindSpecialChars](t_artoftest_common_findspecialchars) |List of special characters that FindExpressions and FindParams recognize. |
![Public class](/icons/pubclass.gif) |[GenericEventArgs&lt;T&gt;](t_artoftest_common_genericeventargs_1) | |
![Public class](/icons/pubclass.gif) |[HierarchyConstraint](t_artoftest_common_hierarchyconstraint) |A Hierarchy constraint can be used to constraint the FindExpression match to a specific hierarchy setup. |
![Public class](/icons/pubclass.gif) |[Histogram](t_artoftest_common_histogram) | |
![Public class](/icons/pubclass.gif) |[MUI](t_artoftest_common_mui) | |
![Public class](/icons/pubclass.gif) |[ParsedElement](t_artoftest_common_parsedelement) |Class that represents a markup element that is being parsed. This is the intermediate state between raw text of the mark-up and the fully parsed, strongly typed Element object that represents it |
![Public class](/icons/pubclass.gif) |[PixelMap](t_artoftest_common_pixelmap) | |
![Public class](/icons/pubclass.gif) |[TreeCrawler&lt;T, V, R&gt;](t_artoftest_common_treecrawler_3) |Crawls an element hierarchy tree. |
![Public class](/icons/pubclass.gif) |[Utils](t_artoftest_common_utils) |Class to provide simple functions for the rest of the framework. |
![Public class](/icons/pubclass.gif) |[WaitAsync](t_artoftest_common_waitasync) |Enables asynchronized waiting on custom conditions |
![Public class](/icons/pubclass.gif) |[WaitCompleteEventArgs](t_artoftest_common_waitcompleteeventargs) |Wait complete event args. |
![Public class](/icons/pubclass.gif) |[WaitResult](t_artoftest_common_waitresult) |Represents a wait result. |
![Public class](/icons/pubclass.gif) |[WaitSync](t_artoftest_common_waitsync) |Waits Synchronously for a condition. |


## Interfaces



 |Interface |Description |
--- |--- |--- |
![Public interface](/icons/pubinterface.gif) |[IAutomationHost](t_artoftest_common_iautomationhost) |Implemented by automation hosts that contain ITargetElement. |
![Public interface](/icons/pubinterface.gif) |[IAutomationHostState](t_artoftest_common_iautomationhoststate) | |
![Public interface](/icons/pubinterface.gif) |[IFindExpression](t_artoftest_common_ifindexpression) |Interface implemented by all FindExpression. |
![Public interface](/icons/pubinterface.gif) |[ISupportSearchHost](t_artoftest_common_isupportsearchhost) |Implemented by hosts that support search |
![Public interface](/icons/pubinterface.gif) |[ITargetElement](t_artoftest_common_itargetelement) |Represents a target element for a specific technology. |
![Public interface](/icons/pubinterface.gif) |[ITestRegion](t_artoftest_common_itestregion) |A test region interface definition. |


## Enumerations



 |Enumeration |Description |
--- |--- |--- |
![Public enumeration](/icons/pubenumeration.gif) |[ActionPointUnitType](t_artoftest_common_actionpointunittype) |The action point unit type. |
![Public enumeration](/icons/pubenumeration.gif) |[FindCompareType](t_artoftest_common_findcomparetype) |The different types of string compares the framework supports. |
![Public enumeration](/icons/pubenumeration.gif) |[FindOperators](t_artoftest_common_findoperators) |List of find operators used in FindExpressions |
![Public enumeration](/icons/pubenumeration.gif) |[NumberCompareType](t_artoftest_common_numbercomparetype) |Numerical compare type (Equals, less than..etc) |
![Public enumeration](/icons/pubenumeration.gif) |[NumberRangeCompareType](t_artoftest_common_numberrangecomparetype) |Numerical range compare type (InRange, outsiderange) |
![Public enumeration](/icons/pubenumeration.gif)![Code example](/icons/CodeExample.png) |[OffsetReference](t_artoftest_common_offsetreference) |Offset references used to adjust the target point (X,Y) of an action. |
![Public enumeration](/icons/pubenumeration.gif) |[ParsedElementType](t_artoftest_common_parsedelementtype) |The type set by the parser when an element is parsed. |
![Public enumeration](/icons/pubenumeration.gif) |[StringCompareType](t_artoftest_common_stringcomparetype) |String compare type (Contains, exact ...etc.) |
![Public enumeration](/icons/pubenumeration.gif) |[TechnologyType](t_artoftest_common_technologytype) |Technology type supported. |
![Public enumeration](/icons/pubenumeration.gif) |[WaitResultType](t_artoftest_common_waitresulttype) |The different Wait results possible. |
![Public enumeration](/icons/pubenumeration.gif) |[XamlStringCompareType](t_artoftest_common_xamlstringcomparetype) | |



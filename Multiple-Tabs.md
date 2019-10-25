存在一个table记录每个project的大概信息，点击某一行的view按钮，需要重新打开一个窗口，展示该project详细信息。
详细信息页面有多个tab页面，每个tab页面都依赖projectId，需要根据projectId进行查询详细信息。
1、设计思路
使用TabPane控件，


引用 https://stackoverflow.com/questions/39164050/javafx-8-tabpanes-and-tabs-with-separate-fxml-and-controllers-for-each-tab
```
fxml
<AnchorPane fx:controller="ABCcontroller.java">  
<TabPane  fx:id="tabPane">
  <tabs>
    <Tab fx:id="fooTab" text="FooTab">
        <fx:include fx:id="fooTabPage" source="fooTabPage.fxml"/>
    </Tab>
    <Tab fx:id="barTab" text="BarTab">
        <fx:include fx:id="barTabPage" source="barTabPage.fxml"/>
    </Tab>
 </tabs>
<TabPane>
</AnchorPane>
ABCcontroller.java

@FXML private TabPane tabPane;
// Inject tab content.
@FXML private Tab fooTab;
// Inject controller
@FXML private FooTabController fooTabPageController;

// Inject tab content.
@FXML private Tab barTab;
// Inject controller
@FXML private BarTabController barTabPageController;
```

注意  · <fx:include fx:id="fooTabPage" source="fooTabPage.fxml"/> · 和 ·@FXML private FooTabController fooTabPageController;· 不能写成fx:id="fooTabPageController" 

    

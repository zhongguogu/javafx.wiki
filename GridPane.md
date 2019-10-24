1、如何设置gridpand网格线
方法一 FXML
    <GridPane GridPane.columnIndex="1"  GridPane.rowIndex="0" gridLinesVisible="true">
方法二 
     gridPane.setGridLinesVisible(true);

可以参考下 https://stackoverflow.com/questions/37619867/how-to-display-gridpane-object-grid-lines-permanently-and-without-using-the-set
https://stackoverflow.com/questions/44993858/how-to-add-border-to-part-of-a-gridpane?noredirect=1&lq=1
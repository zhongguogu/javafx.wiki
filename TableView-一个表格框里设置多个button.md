https://stackoverflow.com/questions/46498649/add-two-button-in-one-column-and-get-the-click-row-value-javafx

```
 Callback<TableColumn<ProjectProperty, String>, TableCell<ProjectProperty, String>> viewResultFactory
            = //
            new Callback<TableColumn<ProjectProperty, String>, TableCell<ProjectProperty, String>>() {


                @Override
                public TableCell call(final TableColumn<ProjectProperty, String> param) {
                    final TableCell<ProjectProperty, String> cell = new TableCell<ProjectProperty, String>() {

                        private final Button viewBtn = new Button("View");
                        private final Button deleteBtn = new Button("Delete");
                        private final HBox pane = new HBox(viewBtn, deleteBtn);

                        {
                            viewBtn.setPrefWidth(150);
                            deleteBtn.setPrefWidth(150);
                            viewBtn.setOnAction(event->{
                                ProjectProperty current = projectTableView.getItems().get(getIndex());
                                logger.info("view project  {} ",current.getProjectName().get());
                            });

                            deleteBtn.setOnAction(event -> {
                                ProjectProperty current = projectTableView.getItems().get(getIndex());
                                logger.info("delete project  {} ",current.getProjectName().get());
                            });
                        }
                        @Override
                        public void updateItem(String item, boolean empty) {
                            super.updateItem(item, empty);
                            if (empty) {
                                setGraphic(null);
                                setText(null);
                            } else {
                                setGraphic(pane);
                                setText(null);
                            }
                        }
                    };
                    return cell;
                }
            };
```
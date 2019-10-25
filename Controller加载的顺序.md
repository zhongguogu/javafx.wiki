···
 private void shwoDetail(ProjectProperty current) {
        Stage newStage  = new Stage();
        try {
            FXMLLoader loader = new FXMLLoader();
            ResourceBundle resources = ResourceBundle.getBundle("bundles/project");
            loader.setResources(resources);
            loader.setLocation(MainApp.class.getResource("/view/project/ProjectDetail.fxml"));
            loader.setControllerFactory(a->ContextUtil.getContext().getBean(a));

            AnchorPane alarm = (AnchorPane) loader.load();
            ProjectDetailController detailController  = (ProjectDetailController)loader.getController();
            detailController.loadData(current);
            Scene scene = new Scene(alarm);
            newStage.setScene(scene);
            newStage.show();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

ProjectDetailController.java
    
···
当执行到  `AnchorPane alarm = (AnchorPane) loader.load();`时，先执行ProjectDetailController的午餐构造函数，然后才会执行
initialize()方法.
如果需要将某个变量current传递给ProjectDetailController时，initialize()方法已经执行完，所以在ProjectDetailController.initialize()是获取不到current变量的，需要重新调用。
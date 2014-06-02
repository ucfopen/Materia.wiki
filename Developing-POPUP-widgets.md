# Installation:

## Getting everything setup

1. Install Materia if you haven't already!
2. Create a new project on clu in the Materia namespace for your widget (i.e. "Stroop Effect").
3. Clone the popup-template project in your-materia/static/widget/sandbox/source
4. Change the folder name of popup-template to match the name of your project (i.e. "stroop-effect")
5. Edit the install.yaml file and change the name from "Popup Template" to your project (i.e. "Popup Template")
6. [@TODO] Checkout the popup-example project
7. cd into the sandbox folder and build the popup-example project with grunt: `grunt --widget=popup-example build`
8. In your browser navigate to `http://localhost:8080/sandbox/popup-example/demo` to view the Popup Example widget. This goes over some examples of how to create a popup widget. You can go through this widget along with its source code (again in your-materia/static/widget/sandbox/source/popup-example) to see how it was created.

## Installing the older flash widget

1. Put the older flash wigt file in your root Materia folder

## Developing your widget

1. cd into the sandbox folder and watch your project with grunt: `grunt --widget=your-widget watch --minify-assets=false --minify-html=false`. This will watch your project source folder for changes and update the widget when you save a new file. The additional minify flags will disable minification which will help make debugging easier.
2. Edit your project source folder in your favorite text editor. **HEY, LISTEN:** Don't edit any files inside the sandbox/your-project folder, only edit the files in sandbox/source/your-project. The grunt task will overwrite any files in sandbox/your-project.
3. View your project at `http://localhost:8080/sandbox/your-project/demo`.

## Finalizing

1. When you're near completion you'll want to install the widget to fully test the final project (and make sure the storage data works)
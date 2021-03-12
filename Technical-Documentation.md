# Usage

Below is the direction of using the application

![](https://github.com/henrykorir/todo-mvc-tdd/blob/master/screenshots/demonstration.jpg)

1 - To add new todo task simply click onto field with text What needs to be done? type name of new todo and press enter.

2 - To change name of existing todo task, double left click this todo task and press enter after finish editing.

3 - To change status of active todo task to completed or completed todo task to active simply click this box.

4 - To change status of all active todos tasks to completed or all completed todos tasks to active (when completed) click this field.

5 - Over here you will see how many todos tasks is still active (not completed).

6 - This filter buttons will let you change view to display all todos or only active or completed todos.

7 - To delete one active or completed todo hover over its task name and click this X when appear.

8 - To delete all completed todos tasks click this element.

# Design Pattern 
The application uses **Model-View-Controller (MVC)** pattern. 

![](https://raw.githubusercontent.com/itrascastro/MVC/9b9a6e1e5e8b586c7f964b48bfb86e200c8eea51/docs/01.mvc.png)
> ## Model
The Model component corresponds to all the data-related logic that the user works with. This can represent either the data that is being transferred between the View and Controller components or any other business logic-related data.

_sources: [Model.js](https://github.com/henrykorir/todo-mvc-tdd/blob/master/js/model.js), [Store.js](https://github.com/henrykorir/todo-mvc-tdd/blob/master/js/store.js)_

> ## View
The View component is used for all the UI logic of the application. 

_sources: [View.js](https://github.com/henrykorir/todo-mvc-tdd/blob/master/js/view.js), [template.js](https://github.com/henrykorir/todo-mvc-tdd/blob/master/js/template.js)_

> ## Controller
Controllers act as an interface between Model and View components to process all the business logic and incoming requests, manipulate data using the Model component and interact with the Views to render the final output.
 
_sources: [Controller.js](https://github.com/henrykorir/todo-mvc-tdd/blob/master/js/controller.js)_

# Testing
The assure quality application, the development of the application follows Test-Driven-Design (TDD) philosophy which entails writing tests first before coding the functions of the app.
The tool used for the testing is jasmine framework

Writing test specification is a below
`

    describe('element removal', function () {
        it('should remove an entry from the model', function () {
			// TODO: write test
			var todo = { id: 42, title: "my todo", completed: true };
			setUpModel([todo]);

			subject.setView("");
			view.trigger("itemRemove", { id: 42 });

			expect(model.remove).toHaveBeenCalledWith(42, jasmine.any(Function));
		});
    });


`

The above test describes element removal and checks that an entry in the model is removed with an expectation that a model's method 'remove' to be called.
The full test: [test](https://github.com/henrykorir/todo-mvc-tdd/tree/master/test)
The [ControllerSpec.js](https://github.com/henrykorir/todo-mvc-tdd/tree/master/test/ControllerSpec.js) has the specifications of the tests and [SpecRunner.js](https://github.com/henrykorir/todo-mvc-tdd/tree/master/test/specrunner.html) is the UI that shows whether the tests _passed_ or _failed_

The successful test run is shown below
![Test run](https://github.com/henrykorir/todo-mvc-tdd/blob/master/screenshots/test.PNG)

The competitor app audit test that is paramount to scaling our app in the future is here
[https://github.com/henrykorir/todo-mvc-tdd/wiki/Competitor-App-Audit](https://github.com/henrykorir/todo-mvc-tdd/wiki/Competitor-App-Audit)

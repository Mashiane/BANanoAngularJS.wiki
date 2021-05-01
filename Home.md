Welcome to the BANanoAngularJS wiki!

`'Static code module
Sub Process_Globals
	Private BANano As BANano
	Private app As AngularApp
	Private btn1 As AngularElement
	Private mh1 As AngularElement
End Sub


Sub Initialize
	'the dependencies of the module
	Dim dependencies As List
	dependencies.Initialize 
	'create the module
	app.Initialize(Me, Main.AppName, dependencies)
	'set the main controller on the body of the page
	'will apply to all components
	app.Controller = "HomeController"
	'
	'define the callback to use for the controller
	'this will be passed the scope
	Dim vscope As BANanoObject
	Dim cb As BANanoObject = BANano.CallBack(Me, "HomeController", Array(vscope))
	'define the dependencies
	Dim deps As List = app.NewList
	deps.Add(app.DEP_SCOPE)      '* IMPORTANT $scope
	deps.Add(cb)
	'add the contoller with dependecies
	app.AddController(Me, "HomeController", deps)
		
	'load the layout for the view
	BANano.LoadLayout("#body", "lcheck")
	
	'another way to initialize state
	Dim data As Map = CreateMap()
	data.put("firstname", "'Anele Mashy Mbanga'")
	data.Put("quantity", 1)
	data.Put("cost", 5)
	app.Init = data
End Sub

Sub HomeController(Scope As BANanoObject)
	'*IMPORTANT
	app.BindScope(Scope)
	'set the state for the message
	app.SetScope("name", "Mashy")
	'
	app.SetScope("fname", "Joe")
	app.SetScope("lname", "Doe")
	'set the background color of the input
	app.SetScope("mycol", "lightblue")
	'
	Dim data As Map = CreateMap()
	data.Put("lname", "Doe")
	data.Put("fname", "Joe")
	app.SetScope("person", data)
	'
	Dim points As List = app.NewList
	points.Add(1)
	points.add(15)
	points.Add(19)
	points.Add(2)
	points.Add(40)
	app.SetScope("points", points)
	'
	'bind event to scope
	app.SetMethod(Me, "changename", Null)
End Sub

Sub changename()
	'change the data to Nomthi
	app.SetScope("name", "Nomthi")
End Sub
`
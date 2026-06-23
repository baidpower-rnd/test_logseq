- Getting Started:
	- PySide is based on [[Qt]] framework that is originally supported by [[C++]] programming language. This is also widely supported by [[Python]].
	- This notes are base on [[PySide6]]. [[RPi]] doesnt support [[PySide6]]. It has support for [[PySide5]]
- First Code:
	- ```Python
	  import sys
	  from PySide6.QtWidgets import QApplication, QWidget
	  
	  app = QApplication(sys.argv)
	  window = QWidget()
	  window.show()
	  
	  sys.exit(app.exec())
	  ```
	- Understanding:
		- `sys` module enables to use command line tools in code
		- Passing `sys.argv` to application -> app can catch any input
		- `app.exec()` starts the event loop.
- Signal & Slot:
	- ```python
	  from PySide6.QtWidgets import QApplication, QPushButton
	  
	  def button_clicked():
	    print("Button Clicked")
	    
	  app = QApplication()
	  button = QPushButton("Click Me")
	  button.show()
	  
	  button.clicked.connect(button_clicked)
	  
	  app.exec()
	  ```
	- Understanding:
		- **Signal** is emitted from any widget
			- **Ex:** `clicked`, `released`, `triggered`
		- **Slot** is where the signal is attached
- Main Window:
	- Main window is a special widget that has some special features. ie:
		- Menu Bar
		- Tool Bar
		- Status Bar
	- ```python
	  class MeinWindow(QMainWindow):
	    def __init__(self, app):
	      super().__init__()
	      self.app = app
	      self.setWindowTitle("My Window")
	      
	      # Menu bar -------------->
	      menu_bar = self.menuBar()
	      
	      file_menu = menu_bar.addMenu("File")
	      quit_action = file_menu.addAction("Quit")
	      
	      # Tool bar -------------->
	      tool_bar = self.toolBar("My Tool Bar")
	      tool_bar.setIconSize(QSize(16, 16))
	      self.addToolBar(tool_bar)
	      
	      tool_bar.addAction(quit_action)
	      
	      tool_bar.addSeparator()
	      tool_bar_button = QPushButton("Click")
	      tool_bar_button.clicked.connect(tool_bar_button_clk)
	      toll_bar.addWidget(tool_bar_button)
	      
	      # Tool bar -------------->
	      self.setStatusBar(QstatusBar(self))
	      
	      # Connection effect with trigger
	      quit_action.triggered.connect(self.quit_app)
	      
	    def quit_app(self):
	      self.app.quit()
	      
	    def tool_bar_button_clk(self):
	      self.statusBar().showMessage("My Message")
	      
	  ```
	- Understanding:
		- `menuBar()` returns the **menu bar** of **main window**.
			- It returns a new menu bar if menu bar is not present already
		- `addMenu()` method adds an entry **File** to **menu bar**
		- `toolBar()` creates or returns an existing **tool bar**
			- @args: (string) -> Text that is sho
		- `addAction()` method adds submenu of **Quit** in **File** menu
		- `addSeparator()` method adds a vertical line in toolbar
		- `QStatusBar()` returns the status bar or creates a new if there is no.
			- The only thing to do is to add the **status bar** in main window.
			- `setStatusBar()` method is used to do so
			- `showMessage()` shows a message on status bar
-
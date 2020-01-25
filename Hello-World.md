## Hello World

Practically every programming language tutorial in the world starts with a Hello World
example. While this tutorial is no different, the example it uses is more complicated than
most other language examples. This is because we base our example around the
`Gtk::Application` and `Gtk::ApplicationWindow` classes. This makes the example
program somewhat longer, and, at first glance, overblown for such a simple GTK+
window. But it also allows good explanations for how GTK+ works and how the Crystal
bindings wrap the APIs into a very good object-oriented system.
__*Listing 1*__ is one of the simplest applications in this tutorial, but it provides the basis
for explaining how a GTK+ application should be organized and how the GTK+ hierarchy
of widgets work. This is the basic code that every GTK+ application you create in Crystal
should have!

__*Listing 1*__ hello_world.cr

```cr
require "gobject/gtk"

class AppWindow < Gtk::ApplicationWindow
  def self.new(app : Gtk::Application)
    super
  end

  def initialize(ptr)
    super(ptr)
  end
end

class MyApp < Gtk::Application
  def self.new(id, flags : Gio::ApplicationFlags)
    super
  end

  def initialize(ptr)
    super(ptr)

    on_activate do |application|
      window = AppWindow.new(self)
      window.connect "destroy", &->quit
      window.show_all
    end
  end
end

app = MyApp.new("org.crystal.mysample", :flags_none)
app.run
```

The `Gtk::ApplicationWindow` class is the main visible window for your application.
Under default conditions, this is the one and only main window visible to the user,
unless the application has been set to “multi-instance” (the default is “single-instance”).
`Gtk::ApplicationWindow` is a `Gtk::Window` subclass that offers extra functionality
for better integration with `Gtk::Application` features. Notably, it can handle both the
application menu as well as the menu bar (see `Gtk::Application.app_menu=()` and
`Gtk::Application.menubar=()`).
When the `Gtk::ApplicationWindow` is used in coordination with the `Gtk::Application` class,
 there is a close relationship between the two classes. Both classes
create new actions (signals) that may be acted upon by either class. But the `Gtk::ApplicationWindow`
 class is responsible for the full functionality of the widgets contained
in the window. It should be noted that the `Gtk::ApplicationWindow` class also creates a
connection for the delete-event that activates the do_quit method of the associated
`Gtk::Application` class.  
`Gtk::Application` is the base class of a GTK application. Its primary purpose is to separate
your program from implementation detail.
The philosophy of `Gtk::Application` is that applications are interested in being told what
needs to happen and when it needs to happen in response to actions from the user.
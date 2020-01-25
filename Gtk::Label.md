## The GTK::Label Widget

Even though __*Listing 1*__ is a complete application, obviously it is not very useful. So let’s
add useful features and method calls to provide visible information and visual appeal to
our application (see __*Listing 2*__).

__*Listing 2*__ hello_world_with_label.cr

```cr
require "gobject/gtk"

class AppWindow < Gtk::ApplicationWindow
  def self.new(app : Gtk::Application)
    super
  end

  def initialize(ptr)
    super(ptr)
    label = Gtk::Label.new("Hello World!")
    label.selectable=true
    add(label)
    set_size_request(200, 100)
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
On line 10, we create `Gtk::Label` with text “Hello World!” contained within it. On line 11, we make that text selectable. This allows the user to select the text and copy it to the clipboard. On line 12,
we add the label to the `Gtk::ApplicationWindow` default container. All main windows in
GTK+ derive from `Gtk::Container`, so it is possible to add widgets to that container. Line
13 resizes `Gtk::ApplicationWindow`.  
There are lots of useful methods that `GTK::Label` supports. The following is list of
some of the more useful ones.
* selectable= : This method turns on/off the text’s selectability.
The default is off. This is very useful for things like error messages,
where the user may wish to copy the text to the clipboard.
* text=: This method replaces the current label text with the
specified new text.
* text_with_mnemonic= : This method replaces the current label
text with the specified new text. The new text may or may not have a
mnemonic contained within it. If characters in the text are preceded
by an underscore, they are underlined, which indicates that they
represent a keyboard accelerator called a mnemonic. The mnemonic
key can be used to activate another widget, chosen automatically, or
explicitly using `Gtk.Label.mnemonic_widget=`.
* text: This method retrieves the current label text.
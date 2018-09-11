```cpp
#include <cppurses/cppurses.hpp>

using namespace cppurses;

int main() {
    // Creating this object initializes CPPurses so it can print to the screen.
    System sys;

    // Create a text string with Attributes, known as a Glyph_string.
    Glyph_string greeting{"Hello, World!", Attribute::Underline};

    // Create Textbox Widget with `greeting` as the initial text.
    Textbox tb{greeting};

    // Set the background and foreground colors of the Textbox.
    set_background(tb, Color::Dark_blue);
    set_foreground(tb, Color::Light_blue);

    // Enable a border to be drawn around the Textbox.
    enable_border(tb);

    // Set the Textbox as the main, or head Widget.
    sys.set_head(&tb);

    // Starts the event loop to display the TUI and process user input.
    return sys.run();
}

```


### Defining a New Widget
```C++
#include <cppurses/cppurses.hpp>
#include <signals/signals.hpp>
#include <cstdint>
#include <utility>
using namespace cppurses;

// Button Widget that emits a signal when clicked.
class Button : public Widget {
   public:
    Button(Glyph_string title) : title_{std::move(title)} {}

    void set_title(Glyph_string title) {
        title_ = std::move(title);
        this->update();  // Post a Paint_event to the event queue.
    }

    // Signals
    sig::Signal<void()> clicked;

   protected:
    bool mouse_press_event(Mouse_button button,
                           Point global,
                           Point local,
                           std::uint8_t device_id) override {
        // Emit Signal if Left Button Pressed
        if (button == Mouse_button::Left) {
            clicked();
        }
        return Widget::mouse_press_event(button, global, local, device_id);
    }

    bool paint_event() override {
        // Calculate Center Position
        std::size_t x{(this->width() / 2) - (title_.length() / 2)};
        std::size_t y{this->height() / 2};
        Point position{x, y};

        // Put Title to Screen
        Painter p{this};
        p.put(title_, position);

        return Widget::paint_event();
    }

   private:
    Glyph_string title_;
};

```
### Using Existing Widgets
```C++
struct Side_pane : public Vertical_layout {
    Textbox& tbox_mirror{this->make_child<Textbox>("Mirror")};
    Button& exit_btn{
        this->make_child<Button>(Glyph_string{"Exit", Attribute::Bold})};

    Side_pane() {
        enable_border(tbox_mirror);
        set_background(tbox_mirror, Color::Light_gray);
        set_foreground(tbox_mirror, Color::Dark_blue);

        exit_btn.height_policy.type(Size_policy::Fixed);
        exit_btn.height_policy.hint(3);
        set_background(exit_btn, Color::Dark_blue);
        set_foreground(exit_btn, Color::Light_gray);

        exit_btn.clicked.connect(System::quit);
    }
};

// Two Textboxes and Button to exit.
struct Two_boxes : public Horizontal_layout {
    Textbox& tbox{this->make_child<Textbox>()};
    Side_pane& side_pane{this->make_child<Side_pane>()};

    Two_boxes() {
        tbox.width_policy.stretch(2);
        tbox.text_changed.connect(slot::set_text(side_pane.tbox_mirror));
    }
};

int main() {
    System sys;

    Two_boxes main_widget;
    sys.set_head(&main_widget);
    Focus::set_focus_to(&main_widget.tbox);

    return sys.run();
}
```
[[https://github.com/a-n-t-h-o-n-y/CPPurses/blob/master/docs/images/two_boxes.gif]]

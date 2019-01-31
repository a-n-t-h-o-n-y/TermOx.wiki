### main.cpp
```cpp
#include <cppurses/cppurses.hpp>

using namespace cppurses;

int main() {
    // Must create this object before any Widgets are created.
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

    // Set the Textbox as the head(top-level) Widget.
    sys.set_head(&tb);

    // Initializes the screen and starts the user input event loop.
    return sys.run();
}

```

### CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.2)

add_executable(main main.cpp)
target_compile_features(main PRIVATE cxx_std_14)
target_compile_options(main PRIVATE -Wall -Wextra)

# `cppurses` if library is installed, otherwise link to actual location.
target_link_libraries(main cppurses ncurses pthread)
```

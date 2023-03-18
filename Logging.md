# Logging to Brain

```cpp

void initialize() {
    pros::lcd::initialize();
    pros::lcd::set_text(1, "Hello David User!");
}
```

then call:
```cpp
pros::lcd::set_text(3, "left_mtr");
pros::lcd::print(3, "left %d", left);
```

# Logging to terminal
```cpp
std::cout << "print_msg_1 " << delay << std::endl;
```
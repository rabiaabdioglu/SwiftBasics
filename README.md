# Swift Programming Notes

This document is a comprehensive collection of notes on Swift programming, compiled from courses and learning experiences. It covers fundamental and advanced Swift topics, as well as SwiftUI and data handling, designed to serve as a quick reference for coding. Each section includes detailed explanations, corrected code, and practical examples to facilitate understanding and application.

---

## Table of Contents

- [Swift Programming Fundamentals](#swift-programming-fundamentals)
  - [Swift Basics](#swift-basics)
    - [Variables and Type Casting](#variables-and-type-casting)
    - [String Operations and Manipulation](#string-operations-and-manipulation)
    - [Control Flow](#control-flow)
    - [Loops](#loops)
    - [Loop Control with Conditional Statements](#loop-control-with-conditional-statements)
    - [Simple Authentication System](#simple-authentication-system)
    - [Array Usage](#array-usage)
    - [Tuples and Validation](#tuples-and-validation)
    - [Dictionaries](#dictionaries)
    - [Functions](#functions)
    - [Function Variations](#function-variations)
    - [Closures](#closures)
    - [Completion Handlers](#completion-handlers)
    - [Structs](#structs)
    - [Classes](#classes)
    - [Virtual Food Order System](#virtual-food-order-system)
  - [Optionals](#optionals)
  - [Generics](#generics)
- [SwiftUI Basics](#swiftui-basics)
  - [State and Binding](#state-and-binding)
  - [Observable Objects](#observable-objects)
  - [State and Event Handling](#state-and-event-handling)
  - [Frame and Layouts](#frame-and-layouts)
  - [Controls Cheat Sheet](#controls-cheat-sheet)
  - [Views Within Views](#views-within-views)
  - [Hierarchical Navigation](#hierarchical-navigation)
  - [Tabbed Navigation](#tabbed-navigation)
  - [ScrollView and List](#scrollview-and-list)
  - [Gestures](#gestures)
  - [Animations](#animations)
- [Advanced Programming in Swift](#advanced-programming-in-swift)
  - [Enums](#enums)
  - [Sets](#sets)
  - [Access Control](#access-control)
  - [Type Casting](#type-casting)
  - [Polymorphism](#polymorphism)
  - [Protocols](#protocols)
  - [Optional Protocols](#optional-protocols)
  - [Property Observers](#property-observers)
  - [Delegates](#delegates)
  - [Error Handling](#error-handling)
  - [Functional Programming](#functional-programming)
  - [Unit Testing](#unit-testing)
  - [Concurrency with Async/Await](#concurrency-with-asyncawait)
- [Working with Data](#working-with-data)
  - [URLs and URLComponents](#urls-and-urlcomponents)
  - [HTTP Requests](#http-requests)
  - [JSON Decoding](#json-decoding)
  - [Fetching Images in SwiftUI](#fetching-images-in-swiftui)
  - [Core Data](#core-data)

---

## Swift Programming Fundamentals

This section covers the core concepts of Swift, providing a foundation for programming.

### Swift Basics

Swift is a powerful, intuitive programming language developed by Apple for iOS, macOS, watchOS, and tvOS apps.

#### Variables and Type Casting

Variables store data, with `let` for constants and `var` for mutable variables. Type casting enables conversion between data types.

```swift
// Example: Weather temperatures
let today = "Wednesday"
let currentTemperature = 80
print("Welcome to a new day!")
print("The temperature on \(today) is \(currentTemperature)°F")
var morningTemperature = 70
print("The temperature on \(today) morning is \(morningTemperature)°F")
morningTemperature = 85
print("The temperature on \(today) evening is \(morningTemperature)°F")
let averageTemperature = 78
morningTemperature = averageTemperature
print("The average temperature this week is \(morningTemperature)°F")
```

#### String Operations and Manipulation

Strings store and manipulate text, supporting concatenation, substring extraction, and more.

```swift
let day = "Tuesday"
print("Today is \(day)")
let hour = "8"
let minutes = "45"
let period = "AM"
var currentTime = hour + ":" + minutes + " " + period
print("The time is \(currentTime)")
print("It is \(currentTime) on \(day)")

let timeZone = "EST"
currentTime += " \(timeZone)"
print("The time is \(currentTime)")

let shortDay = day.prefix(3)
print("Abbreviated day: \(shortDay)")
print("The abbreviation has \(shortDay.count) characters.")
```

#### Control Flow

Control flow directs program execution using `if` and `switch` statements.

```swift
let isLoggedIn = true
if isLoggedIn {
    print("You are logged in. Enjoy your personalized experience!")
} else {
    print("Please log in to access your account.")
}

let userAge = 25
let legalDrinkingAge = 21
if userAge >= legalDrinkingAge {
    print("You are legally allowed to purchase alcohol.")
} else {
    print("Sorry, you must be at least 21 to purchase alcohol.")
}

let userRole = "Admin"
switch userRole {
case "Admin":
    print("You have administrative privileges.")
case "User":
    print("You are a regular user.")
default:
    print("Role not recognized. Contact support.")
}
```

#### Loops

Loops enable repetitive execution using `for`, `while`, and `repeat-while`.

```swift
// For loop: Roll a dice 6 times
for _ in 1...6 {
    let dice = Int.random(in: 1...6)
    print("Rolled a \(dice).")
}

// While loop: Roll two dice until they match
var firstDice = Int.random(in: 1...6)
var secondDice = Int.random(in: 1...6)
while firstDice != secondDice {
    firstDice = Int.random(in: 1...6)
    secondDice = Int.random(in: 1...6)
}
print("Rolled a double \(firstDice).")

// Repeat-while loop
var thirdDice = 0
var fourthDice = 0
repeat {
    thirdDice = Int.random(in: 1...6)
    fourthDice = Int.random(in: 1...6)
} while thirdDice != fourthDice
print("Rolled a double \(thirdDice).")
```

#### Loop Control with Conditional Statements

Use `continue` to skip iterations and `break` to exit loops.

```swift
let totalLevels = 12
let unlockedLevels = 6
let bonusLevel = 4

for currentLevel in 1...totalLevels {
    if currentLevel == bonusLevel {
        print("Skipping bonus level \(bonusLevel).")
        continue
    }
    print("Playing level \(currentLevel).")
    if currentLevel == unlockedLevels {
        let lockedLevels = totalLevels - unlockedLevels
        print("All \(unlockedLevels) levels played. Purchase to unlock \(lockedLevels) levels.")
        break
    }
}
```

#### Simple Authentication System

A basic password and PIN authentication example.

```swift
let savedPassword = "password123"
var enteredPassword = "password123"
if enteredPassword == savedPassword {
    print("Authentication successful. Welcome!")
} else {
    print("Invalid password. Try again.")
}

enteredPassword = "hello"
if enteredPassword == savedPassword {
    print("Authentication successful. Welcome!")
} else {
    print("Invalid password. Try again.")
}

let newPassword = "newPassword"
let confirmPassword = "newPassword"
if newPassword == confirmPassword {
    print("Password successfully changed.")
} else {
    print("Passwords do not match. Try again.")
}
```

#### Array Usage

Arrays store ordered collections, demonstrated with student grades.

```swift
var studentGrades: [String: Int] = [:]
studentGrades["Alice"] = 90
studentGrades["Bob"] = 78
studentGrades["Charlie"] = 85

print("Student Grades:")
for (name, grade) in studentGrades {
    print("\(name): \(grade)")
}

let studentToUpdate = "Bob"
let newGrade = 85
if let oldGrade = studentGrades.updateValue(newGrade, forKey: studentToUpdate) {
    print("\(studentToUpdate)'s grade updated from \(oldGrade) to \(newGrade).")
}

let studentToRemove = "Charlie"
if let removedGrade = studentGrades.removeValue(forKey: studentToRemove) {
    print("\(studentToRemove) removed with grade \(removedGrade).")
}

if studentGrades.isEmpty {
    print("The grade list is empty.")
} else {
    print("There are \(studentGrades.count) students in the list.")
}
```

#### Tuples and Validation

Tuples group multiple values, useful for validation scenarios.

```swift
let userInfo = ("JohnDoe", 1234)
if userInfo.0.isEmpty || userInfo.1 < 0 {
    print("Invalid credentials!")
} else {
    print("Username: \(userInfo.0), Password: \(userInfo.1)")
}

let fullUserInfo = (username: "AliceSmith", password: 5678)
if fullUserInfo.username.isEmpty || fullUserInfo.password < 0 {
    print("Invalid credentials!")
} else {
    print("Username: \(fullUserInfo.username), Password: \(fullUserInfo.password)")
}
```

#### Dictionaries

Dictionaries store key-value pairs, ideal for data like food calories.

```swift
let foodCalories = [
    "Apple": 52,
    "Banana": 89,
    "Orange": 62,
    "Grapes": 67,
    "Strawberries": 32
]

var highestCalorieFood = ""
var lowestCalorieFood = ""
var highestCalories = Int.min
var lowestCalories = Int.max

for (food, calories) in foodCalories {
    if calories > highestCalories {
        highestCalories = calories
        highestCalorieFood = food
    }
    if calories < lowestCalories {
        lowestCalories = calories
        lowestCalorieFood = food
    }
}

print("Highest calorie food: \(highestCalorieFood), \(highestCalories) calories.")
print("Lowest calorie food: \(lowestCalorieFood), \(lowestCalories) calories.")
```

#### Functions

Functions encapsulate reusable code, accepting parameters and returning values.

```swift
func calculateTotalCalories(mealCalories: [Int]) -> Int {
    var totalCalories = 0
    for calories in mealCalories {
        totalCalories += calories
    }
    return totalCalories
}

let breakfastCalories = 350
let lunchCalories = 550
let dinnerCalories = 700
let mealCalories = [breakfastCalories, lunchCalories, dinnerCalories]
let totalCalories = calculateTotalCalories(mealCalories: mealCalories)
print("Total calories for the day: \(totalCalories)")
```

#### Function Variations

Functions support external parameter names, default values, and `inout` parameters.

```swift
// Underscore parameters
func greet(_ firstName: String, _ lastName: String) {
    let fullName = firstName + " " + lastName
    print("Hello, \(fullName)!")
}
greet("John", "Doe")

// External parameter names
func greet(firstName fn: String, lastName ln: String) {
    let fullName = fn + " " + ln
    print("Hello, \(fullName)!")
}
greet(firstName: "Jane", lastName: "Smith")

// Default parameter
func displayScore(_ name: String, score: Int = 0) {
    print("\(name)'s score: \(score)")
}
displayScore("Alice")
displayScore("Bob", score: 100)

// Inout parameter
var playerPoints = 0
func incrementPoints(_ points: inout Int, by amount: Int = 100) {
    points += amount
}
incrementPoints(&playerPoints)
print("Player points: \(playerPoints)")
```

#### Closures

Closures are self-contained code blocks, often used for concise operations.

```swift
// Maximum closure
let maximum = { (num1: Int, num2: Int) -> Int in
    return num1 > num2 ? num1 : num2
}
print(maximum(1, 6)) // Output: 6

// Sorting closure
let letters = ["B", "D", "A", "C"]
let sortedLetters = letters.sorted(by: { $0 < $1 })
print(sortedLetters) // Output: ["A", "B", "C", "D"]

// Inout closure
var waterBottles = 0
let fillWaterDispenser = { (bottles: inout Int) in
    bottles += 100
}
fillWaterDispenser(&waterBottles)
print("Water bottles: \(waterBottles) ml")
```

#### Completion Handlers

Completion handlers are closures called after asynchronous tasks.

```swift
var waterBottle = 1000
func drinkTenMLWater(from bottles: inout Int, completion: (Int) -> Void) {
    bottles -= 10
    completion(bottles)
}

print("Initial water: \(waterBottle) ml")
drinkTenMLWater(from: &waterBottle) { remaining in
    print("Drank 10 ml. Remaining: \(remaining) ml")
}
```

#### Structs

Structs are value types for encapsulating related data and behavior.

```swift
struct Vehicle {
    var color: String
    var name: String
    var topSpeed: Int
    var mileage: Int
    
    func drive() {
        print("\(color) \(name) drives at \(topSpeed) mph!")
    }
    
    mutating func updateMileage(_ newMileage: Int) {
        mileage = newMileage
    }
}

var car = Vehicle(color: "Blue", name: "Car 1", topSpeed: 100, mileage: 5000)
car.drive()
car.updateMileage(6000)
print("Updated mileage: \(car.mileage)")
```

#### Classes

Classes are reference types supporting inheritance.

```swift
class LocalFile {
    let name: String
    let fileExtension: String
    
    init(name: String, fileExtension: String) {
        self.name = name
        self.fileExtension = fileExtension
    }
    
    var fullFileName: String {
        return name + "." + fileExtension
    }
}

let file = LocalFile(name: "image", fileExtension: "png")
print("File name: \(file.fullFileName)")
```

#### Virtual Food Order System

A class-based system for ordering meals and tracking calories.

```swift
class VirtualFoodOrderSystem {
    var selectedMeal = ""
    var isOrdering = true
    
    func welcomeUser() {
        print("Welcome to the Virtual Food Order System!")
    }
    
    func selectMealType() {
        print("Choose a meal type:")
        print("1. Breakfast\n2. Lunch\n3. Dinner")
    }
    
    func orderMeal(mealNumber: Int) {
        switch mealNumber {
        case 1:
            selectedMeal = "Breakfast"
        case 2:
            selectedMeal = "Lunch"
        case 3:
            selectedMeal = "Dinner"
        default:
            print("Invalid input: \(mealNumber)")
            return
        }
        print("Ordering \(selectedMeal).")
    }
    
    func addCalories(calorieCount: Int) {
        print("Added \(calorieCount) calories to \(selectedMeal).")
    }
    
    func checkTotalCalories(calorieCount: inout Int) {
        print("Total calories: \(calorieCount)")
    }
}

struct MealCalories {
    var breakfastCalories = 0
    var lunchCalories = 0
    var dinnerCalories = 0
    
    var totalCalories: Int {
        breakfastCalories + lunchCalories + dinnerCalories
    }
    
    mutating func addCalories(for mealType: String, calories: Int) {
        switch mealType {
        case "Breakfast":
            breakfastCalories += calories
            print("Added \(calories) calories to breakfast.")
        case "Lunch":
            lunchCalories += calories
            print("Added \(calories) calories to lunch.")
        case "Dinner":
            dinnerCalories += calories
            print("Added \(calories) calories to dinner.")
        default:
            break
        }
    }
}

let orderSystem = VirtualFoodOrderSystem()
orderSystem.welcomeUser()

var totalCalories = 0
repeat {
    orderSystem.selectMealType()
    let mealNumber = Int.random(in: 1...3)
    orderSystem.orderMeal(mealNumber: mealNumber)
    
    let option = Int.random(in: 1...3)
    switch option {
    case 1:
        orderSystem.checkTotalCalories(calorieCount: &totalCalories)
    case 2:
        let calorieCount = Int.random(in: 200...800)
        orderSystem.addCalories(calorieCount: calorieCount)
        var meal = MealCalories()
        meal.addCalories(for: orderSystem.selectedMeal, calories: calorieCount)
        totalCalories += calorieCount
    case 3:
        orderSystem.isOrdering = false
        print("Exiting the system.")
    default:
        break
    }
} while orderSystem.isOrdering
```

#### Optionals

Optionals handle the absence of a value, using `?` and `!` for safe unwrapping.

```swift
var optionalName: String? = "John"
if let name = optionalName {
    print("Name: \(name)")
} else {
    print("Name is nil")
}

optionalName = nil
print(optionalName ?? "Default Name")

// Forced unwrapping (use cautiously)
var forcedName: String! = "Jane"
print("Forced name: \(forcedName)")

// Optional chaining
struct Person {
    var address: Address?
}

struct Address {
    var street: String
}

let person = Person()
let street = person.address?.street ?? "No street"
print(street)
```

#### Generics

Generics enable reusable, type-safe code for functions and types.

```swift
func swapValues<T>(_ a: inout T, _ b: inout T) {
    let temp = a
    a = b
    b = temp
}

var x = 5
var y = 10
swapValues(&x, &y)
print("x: \(x), y: \(y)") // x: 10, y: 5

struct Stack<T> {
    private var items: [T] = []
    
    mutating func push(_ item: T) {
        items.append(item)
    }
    
    mutating func pop() -> T? {
        return items.popLast()
    }
}

var intStack = Stack<Int>()
intStack.push(1)
intStack.push(2)
print(intStack.pop() ?? "Empty") // 2
```

---

## SwiftUI Basics

SwiftUI is Apple’s declarative framework for building user interfaces across Apple platforms.

### State and Binding

`@State` and `@Binding` manage view state and create two-way data connections.

```swift
import SwiftUI

struct ContentView: View {
    @State var changeColor = true
    
    var body: some View {
        VStack {
            if changeColor {
                ColorChangeView(colorBinding: $changeColor)
            }
        }
    }
}

struct ColorChangeView: View {
    @Binding var colorBinding: Bool
    
    var body: some View {
        VStack {
            Image(systemName: "swift")
                .resizable()
                .frame(width: 100, height: 100)
                .foregroundColor(colorBinding ? .red : .blue)
            Button(action: {
                colorBinding.toggle()
            }) {
                Text("Toggle Color")
                    .font(.title2)
            }
        }
    }
}
```

### Observable Objects

`@ObservedObject` and `@Published` enable reactive data binding.

```swift
import SwiftUI
import Combine

class ControlViewModel: ObservableObject {
    @Published var isLogoVisible = true
}

struct ContentView: View {
    @ObservedObject var viewModel = ControlViewModel()
    
    var body: some View {
        VStack {
            if viewModel.isLogoVisible {
                ColorChangeView(viewModel: viewModel)
            }
        }
    }
}

struct ColorChangeView: View {
    @ObservedObject var viewModel: ControlViewModel
    
    var body: some View {
        VStack {
            Image(systemName: "swift")
                .resizable()
                .frame(width: 100, height: 100)
                .foregroundColor(viewModel.isLogoVisible ? .red : .blue)
            Button(action: {
                viewModel.isLogoVisible.toggle()
            }) {
                Text("Toggle Logo Visibility")
                    .font(.title2)
            }
        }
    }
}
```

### State and Event Handling

Handle user interactions with state changes and event handlers.

```swift
import SwiftUI

struct SearchUserForm: View {
    @State var userName: String = ""
    
    var body: some View {
        Form {
            TextField("Type User Name", text: $userName)
                .onEditingChanged { status in
                    print("Editing changed: \(status)")
                }
                .onSubmit {
                    print("Searching for \(userName)...")
                }
                .onChange(of: userName) { newValue in
                    print("Username changed to: \(newValue)")
                }
        }
        .padding()
    }
}
```

### Frame and Layouts

`HStack`, `VStack`, and `ZStack` arrange views horizontally, vertically, or in layers.

```swift
struct ContentView: View {
    var body: some View {
        VStack(alignment: .leading, spacing: 20) {
            Image(systemName: "globe")
                .imageScale(.large)
                .foregroundColor(.accentColor)
                .frame(width: 300, alignment: .top)
            Text("Hello, world!")
                .background(Color.pink)
                .frame(width: 200, height: 50)
            Spacer()
            HStack {
                Spacer()
                Text("One")
                Text("Two")
                Text("Three")
                Spacer()
            }
            .frame(width: 300, alignment: .center)
            .background(Color.blue)
            Spacer()
        }
        .background(Color.yellow)
        .padding()
    }
}
```

### Controls Cheat Sheet

Common controls include `_Button_`, `_Toggle_`, `_Stepper_`, `_Slider_`, `_Picker_`, and `_DatePicker_`.

```swift
struct ControlView: View {
    @State private var valueForStepper = 1
    @State private var isShowingToggle = true
    @State private var sizeForSlider: CGFloat = 0.1
    @State private var selectedColor = "Red"
    @State private var selectedDate = Date()
    let colors = ["Red", "Blue", "Green", "Yellow"]
    
    var dateClosedRange: ClosedRange<Date> {
        let min = Calendar.current.date(byAdding: .day, value: -1, to: Date())!
        let max = Calendar.current.date(byAdding: .day, value: 1, to: Date())!
        return min...max
    }
    
    var body: some View {
        NavigationView {
            VStack(spacing: 30) {
                Label("Logo", systemImage: "book")
                    .labelStyle(.titleAndIcon)
                Button(role: .destructive) {
                    print("Cancel button clicked")
                } label: {
                    HStack {
                        Image(systemName: "arrowshape.turn.up.left")
                        Text("Cancel")
                    }
                }
                Toggle(isOn: $isShowingToggle) {
                    Text("Show Content")
                }
                HStack {
                    Text("Number of books: \(valueForStepper)")
                    Stepper("", value: $valueForStepper, in: 1...20)
                }
                VStackhari {
                    Text("Resizable Text").font(.system(size: sizeForSlider * 50))
                    Slider(value: $sizeForSlider)
                }
                .padding()
                Form {
                    Section {
                        DatePicker(selection: $selectedDate, in: dateClosedRange, displayedComponents: .date) {
                            Text("Due Date")
                        }
                    }
                }
                Picker("Color", selection: $selectedColor) {
                    ForEach(colors, id: \.self) { color in
                        Text(color)
                    }
                }
                .pickerStyle(.segmented)
                Text("Selected: \(selectedColor)")
            }
            .padding(30)
        }
    }
}
```

### Views Within Views

Compose views hierarchically with `@State` and `@Binding`.

```swift
struct ChildView: View {
    @Binding var showBook: Bool
    
    var body: some View {
        VStack(spacing: 30) {
            Image(systemName: showBook ? "book.fill" : "book.closed")
                .foregroundColor(.green)
            Button(action: {
                showBook.toggle()
            }) {
                Text(showBook ? "Close Book" : "Open Book")
            }
        }
    }
}

struct ParentView: View {
    @State var showBook = true
    
    var body: some View {
        ChildView(showBook: $showBook)
    }
}
```

### Hierarchical Navigation

`NavigationView` and `NavigationLink` enable hierarchical navigation.

```swift
struct ContentView: View {
    var body: some View {
        let elements = ["Page1", "Page2"]
        let colors = [Color.pink, Color.orange]
        
        NavigationView {
            VStack {
                Text("Select page:")
                    .font(.title)
                ForEach(elements.indices, id: \.self) { index in
                    NavigationLink(destination: Text(elements[index]).font(.title).foregroundColor(colors[index])) {
                        Text(elements[index])
                            .font(.title)
                            .foregroundColor(colors[index])
                    }
                }
            }
            .navigationTitle("Hierarchical Navigation")
            .navigationBarTitleDisplayMode(.inline)
        }
    }
}
```

### Tabbed Navigation

`TabView` organizes content into tabs.

```swift
struct ContentView: View {
    var body: some View {
        TabView {
            Text("Home Page")
                .font(.title)
                .tabItem {
                    Label("Home", systemImage: "house")
                }
            Text("Profile")
                .font(.title)
                .tabItem {
                    Label("Profile", systemImage: "person")
                }
        }
    }
}
```

### ScrollView and List

`ScrollView` and `List` display scrollable content.

```swift
struct FoodItem: Identifiable {
    let id = UUID()
    let name: String
    let calories: Int
}

struct ListAndScrollView: View {
    let foodItems = [
        FoodItem(name: "Pizza", calories: 300),
        FoodItem(name: "Salad", calories: 150),
        FoodItem(name: "Burger", calories: 400),
        FoodItem(name: "Pasta", calories: 350)
    ]
    
    var body: some View {
        NavigationView {
            List {
                Section(header: Text("Information")) {
                    Text("List of foods and their calories")
                        .font(.headline)
                }
                Section(header: Text("Food Items")) {
                    ScrollView {
                        VStack(alignment: .leading, spacing: 20) {
                            ForEach(foodItems) { item in
                                NavigationLink(destination: FoodItemDetailView(foodItem: item)) {
                                    HStack {
                                        Text(item.name)
                                            .font(.headline)
                                        Spacer()
                                        Text("\(item.calories) calories")
                                            .foregroundColor(.gray)
                                    }
                                }
                            }
                        }
                        .padding()
                    }
                    .frame(height: 300)
                }
                Section(footer: Text("Contact")) {
                    Text("Please contact us")
                        .font(.headline)
                }
            }
            .scrollContentBackground(.hidden)
            .padding()
        }
    }
}

struct FoodItemDetailView: View {
    let foodItem: FoodItem
    
    var body: some View {
        VStack(alignment: .leading, spacing: 20) {
            Text(foodItem.name)
                .font(.title)
            Text("\(foodItem.calories) calories")
                .foregroundColor(.gray)
        }
        .padding()
        .navigationBarTitle(foodItem.name)
    }
}
```

### Gestures

SwiftUI supports gestures like taps, long presses, drags, rotations, and magnification.

```swift
struct GestureExamples: View {
    @State private var tapCount = 0
    @State private var isPressed = false
    @State private var position = CGPoint(x: 100, y: 100)
    @State private var angle: Angle = .degrees(0)
    @State private var magnification: CGFloat = 1.0
    
    var body: some View {
        VStack(spacing: 20) {
            Text("Taps: \(tapCount)")
            Rectangle()
                .fill(Color.orange)
                .frame(width: 200, height: 100)
                .cornerRadius(10)
                .onTapGesture {
                    tapCount += 1
                }
            
            Text("Long press the rectangle")
            Rectangle()
                .fill(isPressed ? Color.orange : Color.pink)
                .frame(width: 200, height: 100)
                .cornerRadius(10)
                .onLongPressGesture(minimumDuration: 1.0) {
                    isPressed.toggle()
                }
            
            Text("Drag the circle")
            Circle()
                .fill(Color.orange)
                .frame(width: 100, height: 100)
                .position(position)
                .gesture(
                    DragGesture()
                        .onChanged { value in
                            position = value.location
                        }
                )
            
            Text("Rotate the rectangle")
            Rectangle()
                .fill(Color.blue)
                .frame(width: 200, height: 100)
                .rotationEffect(angle)
                .gesture(
                    RotationGesture()
                        .onChanged { value in
                            angle = value
                        }
                )
            
            Text("Pinch to zoom")
            Image(systemName: "photo")
                .resizable()
                .scaledToFit()
                .frame(width: 200 * magnification, height: 200 * magnification)
                .gesture(
                    MagnificationGesture()
                        .onChanged { value in
                            magnification = value
                        }
                )
        }
        .padding()
    }
}
```

### Animations

SwiftUI provides declarative animations for smooth UI transitions.

```swift
struct AnimationExample: View {
    @State private var isAnimated = false
    
    var body: some View {
        VStack {
            Rectangle()
                .fill(isAnimated ? Color.blue : Color.red)
                .frame(width: 100, height: 100)
                .rotationEffect(.degrees(isAnimated ? 45 : 0))
                .scaleEffect(isAnimated ? 1.5 : 1.0)
                .animation(.easeInOut(duration: 1.0), value: isAnimated)
            
            Button("Toggle Animation") {
                isAnimated.toggle()
            }
            .padding()
        }
    }
}
```

---

## Advanced Programming in Swift

This section explores advanced Swift concepts for building robust, scalable applications.

### Enums

**Explanation**: Enums group related values, enabling type-safe code. They support raw values (e.g., Int, String) for constant data and associated values for additional data. Enums are ideal for modeling states, options, or categories, ensuring invalid values are prevented at compile time. The example below defines enums for weekdays and contact types, followed by a practical use case for checking pasta cooking status.

```swift
// Enums group related values. They ensure type safety and prevent invalid values.
enum Weekday: Int {
    // Haftanın günlerini tanımlar. Raw value ile sıralama yapılır.
    // Defines days of the week with raw values for ordering.
    case monday = 1, tuesday, wednesday, thursday, friday, saturday, sunday
}

// Stores additional data with associated values. Flexible for different data types.
enum Contact {
    case phone(String)
    case email(String)
    case address(String, Int)
}

// Using an enum. Processes values safely.
let day = Weekday.monday
print("Day number: \(day.rawValue)") // Çıktı: 1

let contact = Contact.phone("+1 123-456-7890")
switch contact {
case .phone(let number):
    print("Phone: \(number)")
case .email(let email):
    print("Email: \(email)")
case .address(let street, let number):
    print("Address: \(street), \(number)")
}

// Enum representing cooking status. Defines two states.
enum CookingStatus {
    case cooked, uncooked
}

// Enum representing pasta types. Uses String raw values.
enum PastaType: String {
    case spaghetti, penne, ravioli, rigatoni
}

// Checks if pasta is cooked based on cooking time.
func checkIfCooked(pasta: PastaType, cookingTime: Int) -> CookingStatus {
    // Checks minimum cooking time based on pasta type.
    switch pasta {
    case .spaghetti where cookingTime >= 8:
        return .cooked
    case .penne where cookingTime >= 10:
        return .cooked
    case .ravioli where cookingTime >= 11:
        return .cooked
    case .rigatoni where cookingTime >= 12:
        return .cooked
    default:
        // Returns uncooked if time is insufficient.
        return .uncooked
    }
}

// Example usage. Checks spaghetti with 7 minutes.
let pasta = PastaType.spaghetti
let cookingTime = 7
let status = checkIfCooked(pasta: pasta, cookingTime: cookingTime)
print("\(pasta.rawValue.capitalized) is \(status == .cooked ? "cooked" : "not cooked").")
```

**Notes**:
- Enums prevent runtime errors by limiting values to predefined cases.
- Raw values simplify serialization (e.g., to JSON), while associated values add flexibility.
- The pasta example shows how enums can model real-world logic with conditional checks.

### Sets

**Explanation**: Sets store unique, unordered elements, making them ideal for operations like unions, intersections, and membership tests. Unlike arrays, sets automatically eliminate duplicates, and unlike dictionaries, they don’t require key-value pairs. The example demonstrates basic set operations and common set manipulations.

```swift
// Sets store unique, unordered elements. Prevents duplicates.
var numberSet: Set<Int> = [10, 20, 30]
var numberSet2: Set<Int> = [1, 20, 30, 4, 5]

// Inserting a duplicate has no effect. Uniqueness is maintained.
numberSet.insert(20)
print(numberSet) // Çıktı: [10, 20, 30]

// Removes an element. Returns the removed element or nil.
numberSet.remove(10)
print(numberSet) // Çıktı: [20, 30]

// Union operation. Includes all unique elements from both sets.
let union = numberSet.union(numberSet2)
print("Union: \(union)") // Çıktı: [1, 4, 5, 20, 30]

// Intersection operation. Returns elements common to both sets.
let intersection = numberSet.intersection(numberSet2)
print("Intersection: \(intersection)") // Çıktı: [20, 30]
```

**Notes**:
- Sets are optimized for fast membership tests (`contains`).
- Common operations include `union`, `intersection`, `subtract`, and `symmetricDifference`.
- Use sets when order doesn’t matter, and duplicates must be avoided.

### Access Control

**Explanation**: Access control restricts code access using modifiers (`private`, `fileprivate`, `internal`, `public`, `open`) to enforce encapsulation and modularity. This ensures sensitive data or logic is protected from unintended access. The example shows a struct with different access levels.

```swift
// Access control ensures data privacy. Defines different access levels.
public struct Person {
    // Accessible everywhere, including external modules.
    public var name: String
    
    // Accessible within the same module. Default level.
    internal var age: Int
    
    // Accessible within the same file. File-level privacy.
    fileprivate var address: String
    
    // Accessible only within the struct. Full privacy.
    private var phoneNumber: String
    
    // Initializer. Provides access to all properties.
    public init(name: String, age: Int, address: String, phoneNumber: String) {
        self.name = name
        self.age = age
        self.address = address
        self.phoneNumber = phoneNumber
    }
}

// Example usage. Only accessible properties are reachable.
let person = Person(name: "John", age: 30, address: "123 Main St", phoneNumber: "555-1234")
print(person.name) // Erişilebilir
// print(person.phoneNumber) // Hata: private
```

**Notes**:
- `private` is the most restrictive, limiting access to the enclosing scope.
- `open` allows subclassing and overriding outside the module, unlike `public`.
- Use access control to hide implementation details and expose only necessary APIs.

### Type Casting

**Explanation**: Type casting converts objects between types in an inheritance hierarchy. Upcasting (to a superclass) is implicit, while downcasting (to a subclass) uses `as?` or `as!` and requires safety checks to avoid runtime errors. The example demonstrates both.

```swift
// Base class definition. Subclasses inherit from this.
class Vehicle { }

// Subclass. Inherits from Vehicle.
class Car: Vehicle { }

// Creates an instance of Car.
let myCar = Car()

// Upcasting. Treats Car as Vehicle.
let vehicle: Vehicle = myCar

// Downcasting. Checks if Vehicle is a Car.
if let car = vehicle as? Car {
    print("Downcasted to Car.")
}
```

**Notes**:
- Use `as?` for safe downcasting, returning `nil` if the cast fails.
- `as!` forces downcasting but crashes if the type is incorrect.
- Type casting is common in polymorphic code, like arrays of superclass types.

### Polymorphism

**Explanation**: Polymorphism allows objects of different classes to be treated as a common superclass, calling overridden methods based on the actual object type. This promotes flexibility in object-oriented design. The example shows a base `Animal` class with overridden methods.

```swift
// Base class. Subclasses override this method.
class Animal {
    func makeSound() {
        print("Unknown sound")
    }
}

// Subclass. Customizes makeSound method.
class Dog: Animal {
    override func makeSound() {
        print("Woof!")
    }
}

// Subclass. Customizes makeSound method.
class Cat: Animal {
    override func makeSound() {
        print("Meow!")
    }
}

// Polymorphism. Different classes treated as Animal.
let animals: [Animal] = [Dog(), Cat()]
for animal in animals {
    animal.makeSound() // Her nesne kendi metodunu çağırır.
}
```

**Notes**:
- Polymorphism relies on method overriding and inheritance.
- Use protocols for polymorphism without inheritance (see Protocols section).
- Ensures code is extensible and reusable.

### Protocols

**Explanation**: Protocols define blueprints of methods and properties that conforming types must implement, enabling polymorphism without inheritance. They’re ideal for defining shared behavior across unrelated types. The example shows a protocol for animals.

```swift
// Protocol definition. Conforming classes implement these requirements.
protocol Animal {
    var name: String { get }
    func makeSound()
}

// Class conforming to protocol. Implements requirements.
class Dog: Animal {
    var name: String
    
    // Initializer. Initializes protocol's name property.
    init(name: String) {
        self.name = name
    }
    
    // Implements protocol method. Defines custom behavior.
    func makeSound() {
        print("\(name) says Woof!")
    }
}

// Example usage. Access via protocol.
let dog = Dog(name: "Buddy")
dog.makeSound()
```

**Notes**:
- Protocols support multiple conformance, unlike single inheritance.
- Use `protocol` for interfaces and `extension` for default implementations.
- Protocols are central to Swift’s type-safe design.

### Optional Protocols

**Explanation**: Optional protocols, marked with `@objc`, allow methods to be optional, meaning conforming types don’t need to implement them. This is common in delegate patterns, especially with Objective-C interoperability. The example shows a media player delegate.

```swift
// Optional protocol definition. Marked with @objc.
@objc protocol PlayerDelegate {
    func playerDidFinishPlaying()
    @objc optional func playerDidEncounterError(error: Error)
}

// Class using protocol. Notifies delegate of events.
class Player {
    var delegate: PlayerDelegate?
    
    // Medya oynatma işlemi. Temsilciye olayları bildirir.
    // Plays media. Notifies delegate of events.
    func playMedia() {
        print("Playing media...")
        delegate?.playerDidFinishPlaying()
        let error = NSError(domain: "com.example", code: 100, userInfo: nil)
        delegate?.playerDidEncounterError?(error: error)
    }
}

// Class conforming to protocol. Implements only required method.
class NowPlayingViewController: PlayerDelegate {
    func playerDidFinishPlaying() {
        print("Media finished playing.")
    }
}

// Example usage. Delegate handles events.
let player = Player()
let controller = NowPlayingViewController()
player.delegate = controller
player.playMedia()
```

**Notes**:
- `@objc` is required for optional methods, limiting use to Objective-C-compatible types.
- Use Swift protocols with default implementations for modern optional behavior.
- Common in UIKit delegate patterns (e.g., `UITableViewDelegate`).

### Property Observers

**Explanation**: Property observers (`willSet`, `didSet`) monitor property changes, triggering code before or after a value is set. They’re useful for validation or side effects. The example validates a table’s size.

```swift
// Property observers monitor property changes.
class Table {
    // Observer runs when value changes.
    var size: Int {
        didSet {
            // Checks new value and prints appropriate message.
            if size < 4 {
                print("Warning: Table size is too small.")
            } else {
                print("Table size set to \(size).")
            }
        }
    }
    
    // Initializer. Sets initial value.
    init(size: Int) {
        self.size = size
    }
}

// Example usage. Monitors value changes.
let table = Table(size: 6)
table.size = 3
print("Table size: \(table.size)")
```

**Notes**:
- `didSet` runs after the value changes, `willSet` before.
- Observers don’t trigger during initialization.
- Use for logging, UI updates, or data validation.

### Delegates

**Explanation**: Delegates enable one object to notify another of events, promoting loose coupling. They’re common in event-driven programming, like UI interactions or data updates. The example shows a weather manager notifying a view controller.

```swift
// Delegate protocol. Used to notify of events.
protocol WeatherManagerDelegate: AnyObject {
    func didUpdateWeather(_ weather: Weather)
}

// Struct representing weather data.
struct Weather {
    let temperature: Double
    let description: String
}

// Weather manager. Notifies delegate of events.
class WeatherManager {
    weak var delegate: WeatherManagerDelegate?

    // Fetches weather data and notifies delegate.
    func fetchWeatherData(for city: String) {
        let weather = Weather(temperature: 25.0, description: "Sunny")
        delegate?.didUpdateWeather(weather)
    }
}

// Class implementing delegate. Handles events.
class WeatherViewController: WeatherManagerDelegate {
    let weatherManager = WeatherManager()
    
    // Sets delegate when view loads.
    func viewDidLoad() {
        weatherManager.delegate = self
        weatherManager.fetchWeatherData(for: "New York")
    }
    
    // Called when weather updates.
    func didUpdateWeather(_ weather: Weather) {
        print("Temperature: \(weather.temperature)°C, \(weather.description)")
    }
}

// Example usage. Delegate handles events.
let weatherVC = WeatherViewController()
weatherVC.viewDidLoad()
```

**Notes**:
- Use `weak` to prevent retain cycles with delegates.
- Delegates are single-object communication; use notifications for multiple observers.
- Common in UIKit and SwiftUI for handling user interactions.

### Error Handling

**Explanation**: Swift’s error handling uses `throw`, `try`, and `catch` to manage errors gracefully, preventing crashes. Custom error types conform to the `Error` protocol. The example handles a division-by-zero error.

```swift
// Enum representing error types. Defines specific errors.
enum DivideError: Error {
    case divisionByZero
}

// Division operation. Can throw a division by zero error.
func divide(_ numerator: Int, by denominator: Int) throws -> Int {
    // Checks for division by zero. Throws error if true.
    guard denominator != 0 else {
        throw DivideError.divisionByZero
    }
    return numerator / denominator
}

// Error handling. Catches errors with try.
do {
    let result = try divide(10, by: 2)
    print("Result: \(result)")
} catch DivideError.divisionByZero {
    // Catches division by zero error.
    print("Error: Division by zero.")
} catch {
    // Catches unknown errors.
    print("Unknown error: \(error)")
}
```

**Notes**:
- Use `throws` to mark functions that can throw errors.
- `try` is required for calling throwing functions; `do-catch` handles errors.
- Custom errors improve code clarity and error specificity.

### Functional Programming

**Explanation**: Functional programming emphasizes immutable data, pure functions, and declarative code. Swift’s `map`, `filter`, and `reduce` enable concise data transformations. The example processes numbers and calculates product revenue.

```swift
// Array of numbers. Used for functional operations.
let numbers = [1, 5, 9, 12, 7, 3, 15]

// Map: Transforms each element. Doubles numbers.
let doubled = numbers.map { $0 * 2 }
print("Doubled: \(doubled)") // Çıktı: [2, 10, 18, 24, 14, 6, 30]

// Filter: Selects elements meeting a condition. Greater than 10.
let filtered = doubled.filter { $0 > 10 }
print("Filtered: \(filtered)") // Çıktı: [18, 24, 14, 30]

// Reduce: Combines elements. Sum of filtered numbers.
let sum = filtered.reduce(0, +)
print("Sum: \(sum)") // Çıktı: 86

// Product struct. Stores product information.
struct Product {
    let name: String
    let price: Int
    let category: String
}

// Array of products. Data for functional operations.
let products = [
    Product(name: "iPhone", price: 1000, category: "Electronics"),
    Product(name: "T-Shirt", price: 25, category: "Apparel")
]

// Calculates revenue from electronics.
let electronicsRevenue = products
    .filter { $0.category == "Electronics" } // Kategoriye göre filtreler.
    .map { $0.price } // Fiyatları çeker.
    .reduce(0, +) // Toplamı hesaplar.
print("Electronics revenue: $\(electronicsRevenue)") // Çıktı: $1000
```

**Notes**:
- Functional programming reduces side effects and improves testability.
- Chaining operations (`filter`, `map`, `reduce`) creates readable pipelines.
- Use when transforming collections without mutating state.

### Unit Testing

**Explanation**: Unit tests verify code functionality using XCTest. Assertions like `XCTAssertEqual` check expected results. The example tests an addition function with multiple scenarios.

```swift
import XCTest

// Function to test. Adds two numbers.
func add(_ a: Int, _ b: Int) -> Int {
    return a + b
}
// Test class. Inherits from XCTestCase.
class MyMathTests: XCTestCase {
    // Tests addition. Checks different scenarios.
    func testAddition() {
        XCTAssertEqual(add(2, 3), 5) // Normal toplama.
        XCTAssertEqual(add(0, 0), 0) // Sıfırlarla toplama.
        XCTAssertEqual(add(-5, 5), 0) // Negatif ve pozitif toplama.
    }
}
// Runs tests. All tests are executed automatically.
MyMathTests.defaultTestSuite.run()
```

**Notes**:
- Unit tests isolate code units (e.g., functions) for reliability.
- Use descriptive test names (e.g., `testAddition`) for clarity.
- Run tests regularly to catch regressions.

### Concurrency with Async/Await

**Explanation**: Swift’s `async/await` simplifies asynchronous programming, making code readable and maintainable. It replaces callbacks and completion handlers for tasks like network requests. The example simulates fetching user data.

```swift
import Foundation

// Async function for fetching data. Can throw errors.
func fetchUserData() async throws -> String {
    // Simulated delay. Represents a network call in real-world.
    try await Task.sleep(nanoseconds: 1_000_000_000)
    return "User data fetched"
}

// Runs async operation. Includes error handling.
Task {
    do {
        let data = try await fetchUserData()
        print(data)
    } catch {
        // Hata durumunda bildirir.
        // Reports errors if they occur.
        print("Error: \(error)")
    }
}
```

**Notes**:
- `async` marks functions that run asynchronously.
- `await` suspends execution until the task completes.
- Use `Task` to run async code in synchronous contexts.

---

## Working with Data

This section covers data handling in Swift, including network requests and persistence.

### URLs and URLComponents

**Explanation**: `URLComponents` constructs URLs by specifying components like scheme, host, and path, ensuring valid formatting. It’s safer than string concatenation for URLs. The example builds an HTTPS URL.

```swift
// Builds URLs with components. Ensures safe, structured URLs.
var components = URLComponents()

// Defines protocol. HTTPS used for secure connection.
components.scheme = "https"

// Host name. API or server address.
components.host = "example.com"

// Path. Resource location.
components.path = "/images"

// Constructs and validates URL.
if let url = components.url {
    print("URL: \(url)")
}
```

**Notes**:
- `URLComponents` handles query parameters and encoding automatically.
- Use for API calls or resource access.
- Validates URLs before use, reducing errors.

### HTTP Requests

**Explanation**: HTTP requests fetch data from APIs using `URLSession`. Responses are often JSON, requiring decoding into Swift types. The example retrieves a todo item from a public API.

```swift
import Foundation

// Struct representing JSON data. Codable enables serialization.
struct Todo: Codable {
    let userId: Int
    let id: Int
    let title: String
    let completed: Bool
}

// API URL. Endpoint providing JSON data.
let urlString = "https://jsonplaceholder.typicode.com/todos/1"

// Validates URL. Prevents invalid URLs.
guard let url = URL(string: urlString) else { fatalError("Invalid URL") }

// HTTP request. Fetches data asynchronously.
URLSession.shared.dataTask(with: url) { data, _, error in
    // Error check. Catches network errors.
    guard let data = data, error == nil else {
        print("Error: \(error?.localizedDescription ?? "No data")")
        return
    }
    
    // Decodes JSON into Swift object.
    do {
        let todo = try JSONDecoder().decode(Todo.self, from: data)
        print("Todo: \(todo.title), Completed: \(todo.completed)")
    } catch {
        // Reports decoding errors.
        print("Decoding error: \(error)")
    }
}.resume() // İsteği başlatır.
```

**Notes**:
- `URLSession` is Apple’s networking API, supporting async/await in newer Swift versions.
- Always validate URLs and handle network errors.
- Use `Codable` for JSON parsing (see JSON Decoding).

### JSON Decoding

**Explanation**: JSON decoding converts JSON data into Swift types using `JSONDecoder`. Structs must conform to `Codable` for serialization. The example decodes a JSON string of books.

```swift
// JSON data. Contains book information.
let jsonString = """
[
    {"title": "1984", "author": "George Orwell", "genre": "Dystopian", "rating": 4.8},
    {"title": "The Great Gatsby", "author": "F. Scott Fitzgerald", "genre": "Classic", "rating": 4.7}
]
"""

// Struct representing JSON. Codable enables serialization.
struct Book: Decodable {
    let title: String
    let author: String
    let genre: String
    let rating: Double
}

// Converts JSON to Data object.
let data = Data(jsonString.utf8)

// Decodes JSON into Swift objects.
let books = try! JSONDecoder().decode([Book].self, from: data)

// Prints each book.
books.forEach { book in
    print("\(book.title) by \(book.author), Rating: \(book.rating)")
}
```

**Notes**:
- `Codable` combines `Encodable` and `Decodable` for two-way JSON conversion.
- Use `try` for decoding, handling errors in production code.
- JSON keys must match struct properties or use custom coding keys.

### Fetching Images in SwiftUI

**Explanation**: This SwiftUI view fetches images from a JSON API based on user input. It uses `URLSession` to retrieve JSON, decodes it, and loads images asynchronously, updating the UI on the main thread.

```swift
import SwiftUI

// JSON verisini temsil eden struct. Resim URL'sini içerir.
// Struct representing JSON data. Contains image URL.
struct ImageData: Decodable {
    let id: Int
    let title: String
    let url: URL
}

// SwiftUI view. Fetches and displays images.
struct ImageView: View {
    @State private var image: Image?
    @State private var indexText: String = ""
    
    var body: some View {
        VStack {
            // Takes index input from user.
            TextField("Enter index", text: $indexText)
                .textFieldStyle(.roundedBorder)
                .padding()
            
            // Button to fetch image.
            Button("Fetch Image") {
                fetchImage()
            }
            
            // Displays image or default icon.
            if let image = image {
                image.resizable().scaledToFit()
            } else {
                Image(systemName: "photo").resizable().scaledToFit()
            }
        }
        .padding()
    }
    
    // Fetches image asynchronously.
    func fetchImage() {
        // Validates input and creates URL.
        guard let index = Int(indexText),
              let url = URL(string: "https://jsonplaceholder.typicode.com/photos") else {
            print("Invalid input or URL")
            return
        }
        
        // HTTP request. Fetches JSON data.
        URLSession.shared.dataTask(with: url) { data, _, error in
            guard let data = data, error == nil else {
                print("Error: \(error?.localizedDescription ?? "Unknown")")
                return
            }
            
            do {
                // Decodes JSON and finds matching image.
                let images = try JSONDecoder().decode([ImageData].self, from: data)
                if let imageData = images.first(where: { $0.id == index }),
                   let data = try? Data(contentsOf: imageData.url),
                   let uiImage = UIImage(data: data) {
                    // Updates UI on main thread.
                    DispatchQueue.main.async {
                        self.image = Image(uiImage: uiImage)
                    }
                }
            } catch {
                // Reports decoding errors.
                print("Decoding error: \(error)")
            }
        }.resume()
    }
}
```

**Notes**:
- `@State` manages view state for image and input.
- `DispatchQueue.main.async` ensures UI updates are thread-safe.
- Consider using async/await for modern networking (see Concurrency section).

### Core Data

**Explanation**: Core Data manages persistent data with entities and relationships, using a SQLite backend by default. It’s ideal for complex data models with relationships. The examples below implement CRUD (Create, Read, Update, Delete) operations for a `NoteEntity` with attributes `id` (UUID), `title` (String), and `content` (String).

#### Create Note

**Explanation**: Creates a new note in Core Data by instantiating a `NoteEntity`, assigning a unique ID, setting attributes, and saving the context.

```swift
import CoreData

// Creates a new note. Takes title and content, assigns a unique ID, and saves data.
func createNote(title: String, content: String, context: NSManagedObjectContext) {
    // Creates a new NoteEntity object, representing a Core Data entity.
    let newNote = NoteEntity(context: context)
    
    // Assigns a unique ID (UUID) to distinguish each note.
    newNote.id = UUID()
    
    // Assigns the title and content. User-provided data is stored here.
    newNote.title = title
    newNote.content = content
    
    // Saves the context to persist the data.
    do {
        try context.save()
        print("Note created: \(title)")
    } catch {
        // Reports errors, such as database access issues.
        print("Error creating note: \(error)")
    }
}
```

#### Read Notes

**Explanation**: Retrieves all notes from Core Data using an `NSFetchRequest`, mapping them to a Swift `Note` struct for app use.

```swift
import CoreData

// Struct representing notes. Converts Core Data entities to Swift objects.
struct Note {
    let id: UUID
    let title: String
    let content: String
}

// Fetches all notes from Core Data and converts to Note structs.
func fetchNotes(context: NSManagedObjectContext) -> [Note] {
    // Creates a fetch request for NoteEntity. Used to retrieve data from Core Data.
    let request: NSFetchRequest<NoteEntity> = NoteEntity.fetchRequest()
    
    do {
        // Fetches notes from the database. Returns an empty array on error.
        let notes = try context.fetch(request)
        
        // Maps fetched data to Note structs. Default values prevent errors.
        return notes.map { Note(id: $0.id ?? UUID(), title: $0.title ?? "", content: $0.content ?? "") }
    } catch {
        // Reports errors during data fetching.
        print("Error fetching notes: \(error)")
        return []
    }
}
```

#### Update Note

**Explanation**: Updates an existing note by UUID, modifying its title and content, and saving the changes.

```swift
import CoreData

// Updates an existing note. Finds note by UUID and updates with new data.
func updateNote(note: Note, context: NSManagedObjectContext) {
    // Creates a fetch request for NoteEntity. Targets a specific note by UUID.
    let request: NSFetchRequest<NoteEntity> = NoteEntity.fetchRequest()
    
    // Filters by id to retrieve only the matching note.
    request.predicate = NSPredicate(format: "id == %@", note.id as CVarArg)
    
    do {
        // Retrieves the first matching note. Stops if no match is found.
        if let existingNote = try context.fetch(request).first {
            // Updates the title and content with new data.
            existingNote.title = note.title
            existingNote.content = note.content
            
            // Saves the context to persist changes.
            try context.save()
            print("Note updated: \(note.title)")
        }
    } catch {
        // Reports errors during the update process.
        print("Error updating note: \(error)")
    }
}
```

#### Delete Note

**Explanation**: Deletes a note by UUID, removing it from Core Data and saving the changes.

```swift
import CoreData

// Deletes a note. Finds note by UUID and removes it.
func deleteNote(note: Note, context: NSManagedObjectContext) {
    // Creates a fetch request for NoteEntity. Targets a specific note by UUID.
    let request: NSFetchRequest<NoteEntity> = NoteEntity.fetchRequest()
    
    // Filters by id to retrieve only the matching note.
    request.predicate = NSPredicate(format: "id == %@", note.id as CVarArg)
    
    do {
        // Retrieves the first matching note. Stops if no match is found.
        if let existingNote = try context.fetch(request).first {
            // Deletes the note from Core Data.
            context.delete(existingNote)
            
            // Saves the context to persist changes.
            try context.save()
            print("Note deleted: \(note.title)")
        }
    } catch {
        // Reports errors during deletion.
        print("Error deleting note: \(error)")
    }
}
```

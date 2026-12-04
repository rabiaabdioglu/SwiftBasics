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
- [Swift Project Organization](#swift-project-organization)
  - [Swift Project Structure](#swift-project-structure)
    - [Overview](#overview)
    - [Common Folder Structure](#common-folder-structure)
    - [File Types and Locations](#file-types-and-locations)
  - [Folder Management Practices](#folder-management-practices)
    - [Principles of Organization](#principles-of-organization)
    - [Grouping Strategies](#grouping-strategies)
    - [Naming Conventions](#naming-conventions)
  - [Storage of Application Assets](#storage-of-application-assets)
    - [Fonts](#fonts)
    - [Images](#images)
    - [Colors](#colors)
    - [Strings](#strings)
  - [Custom Views](#custom-views)
    - [Purpose of Custom Views](#purpose-of-custom-views)
    - [Criteria for Creating Custom Views](#criteria-for-creating-custom-views)
    - [Organization and Best Practices](#organization-and-best-practices)
  - [Overlooked but Critical Aspects](#overlooked-but-critical-aspects)
    - [Version Control](#version-control)
    - [Configuration Management](#configuration-management)
    - [Error Handling](#error-handling)
    - [Accessibility](#accessibility)
    - [Localization](#localization)
    - [Continuous Integration and Delivery](#continuous-integration-and-delivery)
    - [Logging and Analytics](#logging-and-analytics)
    - [UI/UX Consistency](#uiux-consistency)
    - [App Permissions and Privacy](#app-permissions-and-privacy)
    - [Documentation](#documentation)
  - [Swift Development Guide](#swift-development-guide)
    - [Testing: Inside and Outside Xcode](#testing-inside-and-outside-xcode)
      - [Why Testing Matters and Test Types](#why-testing-matters-and-test-types)
      - [Testing Inside Xcode: End-to-End Process](#testing-inside-xcode-end-to-end-process)
      - [Testing Outside Xcode: Alternative Tools](#testing-outside-xcode-alternative-tools)
      - [Best Practices for Writing Tests](#best-practices-for-writing-tests)
    - [Commonly Used SDKs](#commonly-used-sdks)
      - [What Are SDKs and Why Use Them?](#what-are-sdks-and-why-use-them)
      - [Popular iOS SDKs and Usage Examples](#popular-ios-sdks-and-usage-examples)
      - [Steps to Integrate an SDK](#steps-to-integrate-an-sdk)
    - [SDK Development with Swift](#sdk-development-with-swift)
      - [Introduction to SDK Development](#introduction-to-sdk-development)
      - [Step-by-Step SDK Development Process](#step-by-step-sdk-development-process)
      - [Example: Building a Simple Analytics SDK](#example-building-a-simple-analytics-sdk)
    - [Memory Management: How to Do It and What to Avoid](#memory-management-how-to-do-it-and-what-to-avoid)
      - [Fundamentals of Memory Management in Swift](#fundamentals-of-memory-management-in-swift)
      - [Detecting and Resolving Memory Issues](#detecting-and-resolving-memory-issues)
      - [Using Xcode Tools for Memory Management](#using-xcode-tools-for-memory-management)
      - [Common Mistakes to Avoid](#common-mistakes-to-avoid)

  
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
---

# Swift Project Organization

Welcome to the ultimate guide for structuring and managing a Swift project for iOS or macOS development. Whether you're building a small app or a large-scale enterprise solution, a well-organized project is the foundation for maintainability, scalability, and team collaboration. This README covers everything you need to know about organizing your Swift codebase, managing application assets (fonts, images, colors, strings), designing custom views, and addressing often-overlooked but critical aspects of app development. Written in a practical, Medium-style format, this guide provides actionable insights, code examples with Turkish comments, and best practices to elevate your Swift projects.

---

## Introduction

Building an iOS or macOS app with Swift is an exciting journey, but without proper organization, your project can quickly become a tangled mess. Imagine trying to find a specific view controller in a folder with hundreds of files or debugging a crash caused by an overlooked memory leak. These issues are preventable with a thoughtful project structure and attention to best practices.

This guide walks you through setting up a Swift project for success. We’ll explore how to organize files and folders, manage assets like fonts and images, create reusable custom views, and address critical but often-ignored aspects like testing, accessibility, and privacy. Whether you’re using UIKit, SwiftUI, or a hybrid approach, these principles apply universally. Code examples include Turkish comments for clarity, reflecting common practices in multilingual teams.

Let’s dive in and build a Swift project that’s clean, scalable, and ready for growth.

---

## Swift Project Structure

### Overview

A Swift project’s structure defines how files and folders are organized within Xcode and the filesystem. A good structure separates concerns (e.g., UI, logic, data), supports your chosen architecture (e.g., MVC, MVVM, Clean Architecture), and makes it easy to onboard new developers. The goal is to create a project where anyone can quickly find what they need—whether it’s a view, a model, or a configuration file.

### Common Folder Structure

Here’s a recommended folder structure for a medium-to-large Swift iOS app using MVVM architecture. Small projects can simplify this, while enterprise apps may add more layers.

```
MyApp/
├── MyApp.xcodeproj/                # Xcode project files
├── MyApp/                          # Source code and resources
│   ├── App/                        # App-wide configuration
│   │   ├── AppDelegate.swift       # UIKit app lifecycle
│   │   ├── SceneDelegate.swift     # UIKit scene management
│   │   ├── MainApp.swift           # SwiftUI entry point
│   │   └── Info.plist              # App metadata
│   ├── Features/                   # Feature-specific modules
│   │   ├── Home/                   # Home screen feature
│   │   │   ├── View/               # UI components
│   │   │   │   ├── HomeView.swift  # SwiftUI view or UIViewController
│   │   │   │   └── HomeCardView.swift # Custom view
│   │   │   ├── ViewModel/          # Business logic
│   │   │   │   └── HomeViewModel.swift
│   │   │   ├── Model/              # Data models
│   │   │   │   └── HomeModel.swift
│   │   │   └── Services/           # API or database logic
│   │   │       └── HomeService.swift
│   │   ├── Profile/               # Profile feature (similar structure)
│   │   └── Settings/              # Settings feature
│   ├── Core/                       # Shared code
│   │   ├── Networking/             # API clients
│   │   │   └── NetworkManager.swift
│   │   ├── Data/                   # Core Data or storage
│   │   │   └── CoreDataManager.swift
│   │   ├── Models/                 # Shared models
│   │   │   └── User.swift
│   │   ├── Extensions/             # Swift extensions
│   │   │   └── UIColor+Extensions.swift
│   │   ├── Utilities/              # Helpers, constants
│   │   │   └── Constants.swift
│   │   └── Views/                  # App-wide custom views
│   │       └── PrimaryButton.swift
│   ├── Resources/                  # Assets
│   │   ├── Assets.xcassets/        # Images, colors
│   │   ├── Fonts/                  # Custom fonts
│   │   ├── Strings/                # Localized strings
│   │   │   └── Localizable.strings
│   │   └── Colors/                 # Programmatic colors
│   │       └── Colors.swift
│   ├── Tests/                      # Unit and UI tests
│   │   ├── UnitTests/              # Logic tests
│   │   │   └── HomeViewModelTests.swift
│   │   └── UITests/                # Interface tests
│   │       └── HomeViewUITests.swift
├── Documentation/                  # Project docs
│   └── README.md
└── Scripts/                        # Build scripts
    └── setup.sh
```

**Explanation**:
- **App/**: Houses app-wide setup, like `AppDelegate` (UIKit) or `MainApp` (SwiftUI), and `Info.plist` for metadata (e.g., permissions, bundle ID).
- **Features/**: Organizes code by feature (e.g., Home, Profile), with subfolders for views, view models, models, and services, promoting modularity.
- **Core/**: Contains reusable code, such as networking, database managers, shared models, extensions, and utilities, to prevent duplication.
- **Resources/**: Centralizes assets like images, fonts, strings, and colors for easy access and updates.
- **Tests/**: Separates unit tests (for logic) and UI tests (for interfaces) to ensure code reliability.
- **Documentation/**: Stores guides, like this README, for team reference.
- **Scripts/**: Includes automation scripts (e.g., SwiftLint setup, code generation).

### File Types and Locations

| **File Type**              | **Location**                     | **Purpose**                                                                 |
|----------------------------|----------------------------------|-----------------------------------------------------------------------------|
| Swift Source Files         | `Features/`, `Core/`             | Classes, structs, protocols, extensions (e.g., `HomeViewModel.swift`).      |
| Xcode Project File         | `MyApp.xcodeproj/`               | Manages build settings and file references.                                 |
| Info.plist                 | `App/`                           | App metadata (e.g., permissions, bundle ID).                                |
| Assets (Images, Colors)    | `Resources/Assets.xcassets/`     | Images and color sets for UI.                                               |
| Fonts                      | `Resources/Fonts/`               | Custom font files (`.ttf`, `.otf`).                                         |
| Localized Strings          | `Resources/Strings/`             | Language-specific `.strings` files.                                         |
| Test Files                 | `Tests/UnitTests/`, `Tests/UITests/` | Unit tests for logic, UI tests for interfaces.                              |
| Documentation              | `Documentation/`                 | README, API docs, design specs.                                             |
| Scripts                    | `Scripts/`                       | Automation scripts (e.g., linting, build phases).                           |

**Notes**:
- Mirror Xcode groups with filesystem folders to avoid version control conflicts.
- Use feature-based organization for modularity, especially in large teams.
- Keep the root folder minimal, delegating files to appropriate subfolders.

---

## Folder Management Practices

### Principles of Organization

A well-organized project is intuitive, scalable, and maintainable. Follow these principles:
- **Modularity**: Isolate features or components to limit the impact of changes.
- **Scalability**: Design for growth, allowing new features without restructuring.
- **Readability**: Use clear names and logical grouping for quick navigation.
- **Separation of Concerns**: Keep UI, logic, data, and services separate (e.g., MVVM).
- **Testability**: Structure code to simplify unit and UI testing.

### Grouping Strategies

1. **Feature-Based Grouping**:
   - Organize by app features (e.g., `Home/`, `Profile/`).
   - Subdivide into `View/`, `ViewModel/`, `Model/`, and `Services/`.
   - Example: `Features/Home/View/HomeView.swift`.

2. **Layer-Based Grouping**:
   - Group by architectural layer (e.g., `Views/`, `ViewModels/`, `Models/`).
   - Suitable for small projects but harder to scale.
   - Example: `Views/HomeView.swift`.

3. **Domain-Based Grouping**:
   - Group by business domain (e.g., `UserManagement/`, `Payments/`).
   - Common in Clean Architecture.
   - Example: `UserManagement/Models/User.swift`.

4. **Shared Code**:
   - Place reusable code in `Core/` (e.g., `Networking/`, `Utilities/`).
   - Example: `Core/Networking/NetworkManager.swift`.

**Example (Feature-Based)**:
```
Features/Home/
├── View/
│   └── HomeView.swift
├── ViewModel/
│   └── HomeViewModel.swift
├── Model/
│   └── HomeModel.swift
└── Services/
    └── HomeService.swift
```

### Naming Conventions

- **Folders**: PascalCase (e.g., `HomeViewModel`, `Networking`).
- **Files**: Match class/struct names, PascalCase (e.g., `HomeView.swift`).
- **Assets**: camelCase (e.g., `profileIcon`, `primaryColor`).
- **Tests**: Append `Tests` (e.g., `HomeViewModelTests.swift`).
- **Consistency**: Follow Swift API Design Guidelines for clarity.

**Example**:
```swift
// Dosya: Features/Home/ViewModel/HomeViewModel.swift
// Manages logic for the Home screen. Follows MVVM pattern.
class HomeViewModel {
    // Stores data. Protected with private access control.
    private var data: [String] = []
    
    // Fetches and updates data. Simulates async operation.
    func fetchData(completion: @escaping () -> Void) {
        DispatchQueue.main.asyncAfter(deadline: .now() + 1) {
            self.data = ["Item 1", "Item 2"]
            completion()
        }
    }
}
```

**Notes**:
- Use Xcode’s “New Group from Selection” to align groups with filesystem.
- Avoid deep nesting (3–4 levels max) for simplicity.
- Document folder purposes in comments or this README for team clarity.

---

## Storage of Application Assets

Assets like fonts, images, colors, and strings define your app’s visual and textual identity. Centralizing them ensures consistency and simplifies updates.

### Fonts

**Storage Location**: `Resources/Fonts/`
- Store font files (`.ttf`, `.otf`) in a dedicated folder.
- Register fonts in `Info.plist` under `UIAppFonts`.
- Use a Swift extension or enum for consistent access.

**Example**:
```
Resources/Fonts/
├── OpenSans-Regular.ttf
├── OpenSans-Bold.ttf
└── OpenSans-Italic.ttf
```

```xml
<!-- Info.plist -->
<key>UIAppFonts</key>
<array>
    <string>Fonts/OpenSans-Regular.ttf</string>
    <string>Fonts/OpenSans-Bold.ttf</string>
    <string>Fonts/OpenSans-Italic.ttf</string>
</array>
```

```swift
// Dosya: Core/Extensions/UIFont+Extensions.swift
// Defines fonts centrally. Ensures consistent usage.
extension UIFont {
    static let openSansRegular = UIFont(name: "OpenSans-Regular", size: 16)!
    static let openSansBold = UIFont(name: "OpenSans-Bold", size: 16)!
    static let openSansItalic = UIFont(name: "OpenSans-Italic", size: 16)!
}

// Usage example. Applies font to a view.
let label = UILabel()
label.font = .openSansBold
```

**Notes**:
- Verify font names, as file names may differ from internal names.
- Support dynamic type with `UIFontMetrics` for accessibility.
- Include only necessary font weights to minimize app size.

### Images

**Storage Location**: `Resources/Assets.xcassets/`
- Use Xcode’s asset catalog for images and icons.
- Organize into folders (e.g., `Icons/`, `Backgrounds/`).
- Support multiple resolutions (@1x, @2x, @3x) or use vector PDFs/SVGs.

**Example**:
```
Resources/Assets.xcassets/
├── Icons/
│   ├── profileIcon.imageset/
│   │   ├── profileIcon@2x.png
│   │   └── profileIcon@3x.png
├── Backgrounds/
│   ├── appBackground.imageset/
│   │   └── appBackground.pdf
```

```swift
// Dosya: Features/Home/View/HomeView.swift
// Resmi bir görünümde kullanır. Asset catalog'dan çeker.
// Uses an image in a view. Pulls from asset catalog.
let imageView = UIImageView(image: UIImage(named: "profileIcon"))
```

**Notes**:
- Asset catalogs support dark mode and dynamic images.
- Use descriptive names (e.g., `profileIcon` vs. `img1`).
- Compress images to reduce app size (e.g., with ImageOptim).

### Colors

**Storage Location**: `Resources/Assets.xcassets/` or `Resources/Colors/`
- Store colors in `Assets.xcassets` for light/dark mode support.
- Alternatively, define programmatically in a Swift file.

**Example (Asset Catalog)**:
```
Resources/Assets.xcassets/
├── primaryColor.colorset/
│   ├── Contents.json
│   ├── Light.colorset/
│   └── Dark.colorset/
```

**Example (Swift File)**:
```swift
// Dosya: Resources/Colors/Colors.swift
// Defines colors centrally. Ensures consistent theming.
enum AppColor {
    static let primary = UIColor(red: 0.2, green: 0.4, blue: 0.6, alpha: 1.0)
    static let secondary = UIColor(red: 0.8, green: 0.2, blue: 0.3, alpha: 1.0)
}

// Color extension for SwiftUI. Ensures SwiftUI compatibility.
extension Color {
    static let primary = Color(AppColor.primary)
    static let secondary = Color(AppColor.secondary)
}

// Usage example. Applies color to a view.
let view = UIView()
view.backgroundColor = AppColor.primary
```

**Notes**:
- Asset catalogs simplify dynamic theming (e.g., dark mode).
- Use semantic names (e.g., `primary`, `accent`) for flexibility.
- Define a color palette early for visual consistency.

### Strings

**Storage Location**: `Resources/Strings/`
- Store localized strings in `.strings` files per language.
- Use `NSLocalizedString` or SwiftUI’s `LocalizedStringKey`.
- Organize by feature or domain for large apps.

**Example**:
```
Resources/Strings/
├── en.lproj/
│   └── Localizable.strings
├── tr.lproj/
│   └── Localizable.strings
```

```plaintext
/* en.lproj/Localizable.strings */
"welcome_message" = "Welcome to the app!";
"home_button_title" = "Home";

/* tr.lproj/Localizable.strings */
"welcome_message" = "Uygulamaya hoş geldiniz!";
"home_button_title" = "Ana Sayfa";
```

```swift
// Dosya: Features/Home/View/HomeView.swift
// Uses localized string. Supports language switching.
let label = UILabel()
label.text = NSLocalizedString("welcome_message", comment: "Welcome message for home screen")

// SwiftUI example. Localization handled automatically.
Text("welcome_message")
```

**Notes**:
- Provide `comment` in `NSLocalizedString` for translator context.
- Test localization with Xcode previews or device settings.
- Use tools like `genstrings` to extract strings from code.

---

## Custom Views

### Purpose of Custom Views

Custom views encapsulate reusable UI components, reducing code duplication and ensuring design consistency. They’re essential for:
- **Reusable UI**: Buttons, cards, or headers used across screens.
- **Complex Layouts**: Widgets with intricate designs or animations.
- **Consistent Styling**: Enforcing app-branded UI elements.
- **Testability**: Isolating UI for snapshot or UI tests.

### Criteria for Creating Custom Views

Create a custom view when:
1. **Reusability**: The component appears in multiple places (e.g., a styled button).
2. **Complexity**: The view has multiple subviews or custom logic (e.g., a progress bar).
3. **Consistency**: The component enforces a uniform design (e.g., branded text fields).
4. **Testability**: The view needs isolated testing (e.g., a custom picker).
5. **Encapsulation**: The component hides implementation details.

**When NOT to Create**:
- If the view is used once and simple (use inline code).
- If it duplicates framework components with minimal tweaks.

### Organization and Best Practices

**Storage Location**: `Features/[Feature]/View/` or `Core/Views/`
- Feature-specific views: `Features/Home/View/HomeCardView.swift`.
- App-wide views: `Core/Views/PrimaryButton.swift`.

**Example (SwiftUI)**:
```swift
// Dosya: Core/Views/PrimaryButton.swift
// Primary button. Ensures consistent styling across the app.
import SwiftUI

struct PrimaryButton: View {
    let title: String
    let action: () -> Void
    
    var body: some View {
        // Button style. Color and font defined centrally.
        Button(action: action) {
            Text(title)
                .font(.system(size: 16, weight: .bold))
                .foregroundColor(.white)
                .padding()
                .frame(maxWidth: .infinity)
                .background(Color.primary)
                .cornerRadius(8)
        }
    }
}

// Usage example. Uses button in a view.
struct HomeView: View {
    var body: some View {
        PrimaryButton(title: NSLocalizedString("home_button_title", comment: "Home button")) {
            print("Button tapped")
        }
        .padding()
    }
}
```

**Example (UIKit)**:
```swift
// Dosya: Core/Views/PrimaryButton.swift
// Primary button. Provides customized styling for UIKit.
import UIKit

class PrimaryButton: UIButton {
    // Initializer. Sets style programmatically.
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupStyle()
    }
    
    required init?(coder: NSCoder) {
        super.init(coder: coder)
        setupStyle()
    }
    
    // Defines button style. Uses centralized color and font.
    private func setupStyle() {
        setTitleColor(.white, for: .normal)
        titleLabel?.font = .openSansBold
        backgroundColor = AppColor.primary
        layer.cornerRadius = 8
        contentEdgeInsets = UIEdgeInsets(top: 12, left: 16, bottom: 12, right: 16)
    }
    
    // Updates title. Supports localization.
    func configure(withTitle title: String) {
        setTitle(title, for: .normal)
    }
}

// Usage example. Uses button in a view.
let button = PrimaryButton()
button.configure(withTitle: NSLocalizedString("home_button_title", comment: "Home button"))
button.addTarget(self, action: #selector(buttonTapped), for: .touchUpInside)
```

**Best Practices**:
1. **Single Responsibility**: Focus on one UI component.
2. **Configurability**: Allow customization via parameters.
3. **Reusability**: Design for broad use cases.
4. **Accessibility**: Support VoiceOver, dynamic type, high contrast.
5. **Testing**: Write UI tests (e.g., snapshot tests).
6. **Documentation**: Include comments and usage examples.

**Notes**:
- Prefer SwiftUI for declarative UI and live previews.
- For UIKit, use programmatic views for better version control.
- Organize views by scope (feature-specific vs. app-wide).

---

## Overlooked but Critical Aspects

Beyond structure and assets, several aspects are often ignored but critical for a production-ready app. These ensure reliability, user satisfaction, and maintainability.

### Version Control

- **Branch Strategy**: Use branches like `main`, `develop`, and `feature/xyz` for organized development.
- **Commit Messages**: Write clear, concise messages (e.g., “Add HomeViewModel data fetching”).
- **.gitignore**: Exclude unnecessary files (e.g., `DerivedData/`, `.DS_Store`, Xcode user data).

**Example (.gitignore)**:
```
# Xcode
DerivedData/
*.xcuserstate
*.xcworkspacedata
```

**Notes**:
- Use Git flow or a simplified branching model.
- Regularly merge and resolve conflicts to avoid delays.
- Document branching strategy in `Documentation/`.

### Configuration Management

- **Config Files**: Centralize API keys, URLs, and constants in `Constants.swift` or `.xcconfig` files.
- **Environment Variables**: Support development, staging, and production environments.
- **Security**: Avoid hardcoding sensitive data; use keychain or environment variables.

**Example**:
```swift
// Dosya: Core/Utilities/Constants.swift
// Defines constants centrally. Ensures secure access.
enum Constants {
    static let baseURL = "https://api.example.com"
    static let apiKey = ProcessInfo.processInfo.environment["API_KEY"] ?? ""
}
```

**Notes**:
- Use `.xcconfig` for build-time configurations.
- Store secrets in CI/CD pipelines or secure vaults.
- Document configuration setup in `README.md`.

### Error Handling

- **Comprehensive Handling**: Catch errors in API calls, file operations, and user inputs.
- **User Feedback**: Display clear, actionable error messages.
- **Avoid Fatal Errors**: Reserve `fatalError` for development; use graceful recovery in production.

**Example**:
```swift
// Dosya: Features/Home/Services/HomeService.swift
// Data fetching with error handling. Returns user-friendly messages.
enum NetworkError: Error {
    case invalidURL
    case noData
}

class HomeService {
    // Fetches data asynchronously. Can throw errors.
    func fetchData() async throws -> [String] {
        guard let url = URL(string: Constants.baseURL) else {
            throw NetworkError.invalidURL
        }
        let (data, _) = try await URLSession.shared.data(from: url)
        guard !data.isEmpty else {
            throw NetworkError.noData
        }
        // Processes data. In real apps, JSON is decoded.
        return ["Item 1", "Item 2"]
    }
}

// Usage example. Catches errors and notifies user.
Task {
    do {
        let service = HomeService()
        let data = try await service.fetchData()
        print("Data: \(data)")
    } catch NetworkError.invalidURL {
        print("Hata: Geçersiz URL")
    } catch NetworkError.noData {
        print("Hata: Veri bulunamadı")
    } catch {
        print("Bilinmeyen hata: \(error)")
    }
}
```

**Notes**:
- Use custom error types for clarity.
- Log errors for debugging (see Logging section).
- Test error paths with unit tests.
  
### Accessibility

- **VoiceOver**: Add accessibility labels and traits to UI elements.
- **Dynamic Type**: Support scalable text sizes.
- **Contrast**: Ensure sufficient color contrast for readability.

**Example**:
```swift
// Dosya: Core/Views/PrimaryButton.swift
// Accessible button. Supports VoiceOver and dynamic type.
let button = PrimaryButton()
button.configure(withTitle: NSLocalizedString("home_button_title", comment: "Home button"))
button.accessibilityLabel = "Ana Sayfa Düğmesi"
button.accessibilityHint = "Ana ekrana gider"
button.titleLabel?.adjustsFontForContentSizeCategory = true
```

**Notes**:
- Test with VoiceOver and Accessibility Inspector.
- Support all users, including those with visual or motor impairments.
- Document accessibility features in `README.md`.

### Localization

- **Strings**: Use `Localizable.strings` from the start.
- **Layouts**: Support right-to-left (RTL) languages.
- **Testing**: Verify localization with device language changes.

**Example**:
```swift
// Dosya: Features/Home/View/HomeView.swift
// Uses localized string. Supports multiple languages.
let label = UILabel()
label.text = NSLocalizedString("welcome_message", comment: "Welcome message")
```

**Notes**:
- Use `genstrings` to extract strings.
- Work with translators early for accurate translations.
- Test RTL layouts (e.g., Arabic, Hebrew).

### Continuous Integration and Delivery

- **CI Pipelines**: Automate builds, tests, and deployments (e.g., GitHub Actions, Jenkins).
- **Code Quality**: Run linters (SwiftLint) and formatters (SwiftFormat).
- **Deployment**: Use Fastlane for app distribution.

**Example (GitHub Actions)**:
```yaml
# Dosya: .github/workflows/ci.yml
# CI workflow. Runs tests and checks code.
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run Tests
        run: xcodebuild test -scheme MyApp -destination 'platform=iOS Simulator,name=iPhone 14'
```

**Notes**:
- Fail builds if tests or linters fail.
- Automate App Store uploads with Fastlane.
- Document CI setup in `Documentation/`.

### Logging and Analytics

- **Logging**: Use tools like Sentry or Firebase Crashlytics for crash reporting.
- **Analytics**: Track user behavior with Firebase Analytics or Mixpanel.
- **Privacy**: Anonymize data and comply with GDPR/CCPA.

**Example**:
```swift
// Dosya: Core/Utilities/Logger.swift
// Logger. Records errors centrally.
import os.log

struct Logger {
    // Logs error message. Sends to external service in production.
    static func logError(_ message: String) {
        os_log("Hata: %{public}@", log: .default, type: .error, message)
        // Sentry.log(message) // Örnek harici servis entegrasyonu
    }
}

// Usage example. Logs error when caught.
do {
    try riskyOperation()
} catch {
    Logger.logError("Riskli işlem hatası: \(error)")
}
```

**Notes**:
- Log only necessary data to respect user privacy.
- Use structured logging for easier analysis.
- Integrate analytics early for data-driven decisions.

### UI/UX Consistency

- **Design System**: Define reusable components (e.g., buttons, colors).
- **Animations**: Optimize transitions for smooth performance.
- **Feedback**: Provide visual cues for user actions (e.g., button taps).

**Example**:
```swift
// Dosya: Core/Views/PrimaryButton.swift
// Animated button. Responds to user interaction.
class PrimaryButton: UIButton {
    override var isHighlighted: Bool {
        didSet {
            // Animation on press. Provides visual feedback.
            UIView.animate(withDuration: 0.2) {
                self.transform = self.isHighlighted ? .init(scaleX: 0.95, y: 0.95) : .identity
            }
        }
    }
}
```

**Notes**:
- Follow Apple’s Human Interface Guidelines.
- Test UI on multiple device sizes and orientations.
- Use Figma or Sketch for design handoff.

### App Permissions and Privacy

- **Permissions**: Request only necessary permissions (e.g., camera, location).
- **Privacy Policy**: Include a policy link in the app.
- **Transparency**: Explain why permissions are needed.

**Example**:
```xml
<!-- Info.plist -->
<key>NSPhotoLibraryUsageDescription</key>
<string>Fotoğraflarınıza erişmek için izniniz gerekiyor.</string>
```

**Notes**:
- Comply with App Store guidelines.
- Test permission flows to ensure user trust.
- Update privacy policy for new features.

### Documentation

- **Code Comments**: Explain complex logic with comments.
- **README**: Document setup, architecture, and conventions.
- **API Docs**: Use tools like SwiftDoc for public APIs.

**Example**:
```swift
// Dosya: Core/Networking/NetworkManager.swift
// Network manager. Centralizes API calls.
class NetworkManager {
     // Singleton instance. Provides shared access.
    static let shared = NetworkManager()
    
    // Fetches data asynchronously. Includes error handling.
    func fetch<T: Decodable>(url: URL) async throws -> T {
        let (data, _) = try await URLSession.shared.data(from: url)
        return try JSONDecoder().decode(T.self, from: data)
    }
}
```
---
# Swift Development Guide

---

## Testing: Inside and Outside Xcode

Testing ensures code reliability, maintainability, and a great user experience in iOS apps. Xcode provides robust built-in testing tools, while external tools offer flexibility for specific needs.

### Why Testing Matters and Test Types
- **Purpose**: Catch bugs early, ensure code correctness, and support refactoring.
- **Test Types**:
  - **Unit Tests**: Verify individual functions or classes.
  - **Integration Tests**: Check how modules interact.
  - **UI Tests**: Validate user interface interactions.
  - **Performance Tests**: Measure code efficiency.
  - **Snapshot Tests**: Compare visual outputs.

### Testing Inside Xcode: End-to-End Process
Xcode’s **XCTest** and **XCUITest** frameworks enable comprehensive testing. Below is a step-by-step guide to writing unit and UI tests for a to-do list app.

#### Step 1: Set Up the Test Target
1. Open your Xcode project or create a new one (e.g., `TodoApp`).
2. Go to **File → New → Target → iOS Unit Testing Bundle**. Name it `TodoAppTests`.
3. For UI tests, add an **iOS UI Testing Bundle** named `TodoAppUITests`.
4. Ensure the test targets are linked to your main app target in **Build Phases**.

#### Step 2: Configure the Test File
- Xcode auto-generates a test file (e.g., `TodoAppTests.swift`).
- Use `@testable import TodoApp` to access the app’s code in the test target.

#### Step 3: Write a Unit Test
**Scenario**: Test a `TodoManager` class’s `addTask` function, which adds tasks to a list and rejects empty tasks.
```swift
// TodoManager.swift
class TodoManager {
    private var tasks: [String] = []
    
    func addTask(_ task: String) -> Bool {
        guard !task.isEmpty else { return false }
        tasks.append(task)
        return true
    }
    
    func getTasks() -> [String] {
        return tasks
    }
}
```

**Test Code**:
```swift
import XCTest
@testable import TodoApp

class TodoManagerTests: XCTestCase {
    var manager: TodoManager!
    
    override func setUp() {
        super.setUp()
        manager = TodoManager() // Initialize before each test
    }
    
    override func tearDown() {
        manager = nil // Clean up after each test
        super.tearDown()
    }
    
    func testAddTask_ValidTask_ReturnsTrue() {
        // Arrange
        let task = "Buy groceries"
        
        // Act
        let result = manager.addTask(task)
        
        // Assert
        XCTAssertTrue(result, "Adding a valid task should return true")
        XCTAssertEqual(manager.getTasks(), ["Buy groceries"], "Task should be added to the list")
    }
    
    func testAddTask_EmptyTask_ReturnsFalse() {
        // Arrange
        let task = ""
        
        // Act
        let result = manager.addTask(task)
        
        // Assert
        XCTAssertFalse(result, "Adding an empty task should return false")
        XCTAssertEqual(manager.getTasks(), [], "Task list should remain empty")
    }
    
    func testAddTask_Performance() {
        measure {
            // Test performance of adding 1000 tasks
            for i in 0..<1000 {
                _ = manager.addTask("Task \(i)")
            }
        }
    }
}
```

#### Step 4: Write a UI Test
**Scenario**: Test a SwiftUI view with a text field and button to add tasks.
```swift
// ContentView.swift
import SwiftUI

struct ContentView: View {
    @StateObject private var manager = TodoManager()
    @State private var taskInput = ""
    
    var body: some View {
        VStack {
            TextField("Enter task", text: $taskInput)
                .accessibilityIdentifier("taskInput")
            Button("Add Task") {
                _ = manager.addTask(taskInput)
            }
            .accessibilityIdentifier("addButton")
            List(manager.getTasks(), id: \.self) { task in
                Text(task)
                    .accessibilityIdentifier("task_\(task)")
            }
        }
    }
}
```

**UI Test Code**:
```swift
import XCTest

class TodoAppUITests: XCTestCase {
    override func setUp() {
        super.setUp()
        continueAfterFailure = false
        XCUIApplication().launch()
    }
    
    func testAddTask_ValidInput_AddsToList() {
        // Arrange
        let app = XCUIApplication()
        let taskInput = app.textFields["taskInput"]
        let addButton = app.buttons["addButton"]
        
        // Act
        taskInput.tap()
        taskInput.typeText("Buy groceries")
        addButton.tap()
        
        // Assert
        let taskLabel = app.staticTexts["task_Buy groceries"]
        XCTAssertTrue(taskLabel.exists, "Task should appear in the list")
    }
    
    func testAddTask_EmptyInput_DoesNotAdd() {
        // Arrange
        let app = XCUIApplication()
        let addButton = app.buttons["addButton"]
        
        // Act
        addButton.tap()
        
        // Assert
        let taskLabel = app.staticTexts["task_"]
        XCTAssertFalse(taskLabel.exists, "Empty task should not be added")
    }
}
```

#### Step 5: Run Tests
1. Press **Cmd+U** or click the diamond icon next to the test method in Xcode.
2. View test coverage in the **Test Navigator** or **Code Coverage** tab.
3. Debug failures using logs or breakpoints.

#### Step 6: Analyze Coverage
- Enable code coverage in **Test Plans** (Xcode → Edit Scheme → Test → Options).
- Aim for >80% coverage for critical modules.
- Check the **Coverage** tab to identify untested code.

### Testing Outside Xcode: Alternative Tools
External tools provide flexibility for advanced testing or CI/CD integration.

- **Quick/Nimble**: Expressive syntax for readable tests.
  - **Setup**: Add via Swift Package Manager (`https://github.com/Quick/Quick`).
  - **Example**:
    ```swift
    import Quick
    import Nimble

    class TodoManagerSpec: QuickSpec {
        override func spec() {
            var manager: TodoManager!
            
            beforeEach {
                manager = TodoManager()
            }
            
            describe("addTask") {
                it("adds a valid task") {
                    expect(manager.addTask("Buy groceries")).to(beTrue())
                    expect(manager.getTasks()).to(equal(["Buy groceries"]))
                }
                
                it("rejects an empty task") {
                    expect(manager.addTask("")).to(beFalse())
                    expect(manager.getTasks()).to(beEmpty())
                }
            }
        }
    }
    ```

- **Fastlane**: Automates testing in CI/CD pipelines.
  - **Setup**: Install Fastlane (`gem install fastlane`) and create a `Fastfile`.
  - **Example**:
    ```ruby
    lane :run_tests do
      scan(
        scheme: "TodoApp",
        devices: ["iPhone 15"],
        code_coverage: true
      )
    end
    ```
  - Run: `fastlane run_tests`.

- **iOSSnapshotTestCase**: For snapshot testing of SwiftUI views.
  - **Setup**: Add via SPM (`https://github.com/uber/ios-snapshot-test-case`).
  - **Example**:
    ```swift
    import SnapshotTesting
    import SwiftUI

    class SnapshotTests: XCTestCase {
        func testContentView() {
            let view = ContentView()
            assertSnapshot(matching: view, as: .image(precision: 0.9))
        }
    }
    ```

### Best Practices for Writing Tests
- **Follow AAA Pattern**: Arrange (setup), Act (execute), Assert (verify).
- **Descriptive Names**: Use `test[Method]_[Condition]_[ExpectedResult]` (e.g., `testAddTask_EmptyInput_DoesNotAdd`).
- **Isolation**: Ensure tests are independent; use `setUp` and `tearDown`.
- **Mocking**: Simulate dependencies (e.g., network calls).
  ```swift
  protocol NetworkServiceProtocol {
      func fetchData() async -> String
  }

  class MockNetworkService: NetworkServiceProtocol {
      func fetchData() async -> String {
          return "Mock Data"
      }
  }
  ```
- **Coverage Goals**: Aim for high coverage but prioritize critical paths.
- **CI/CD Integration**: Use Fastlane or GitHub Actions for automated testing.

---

## Commonly Used SDKs

SDKs (Software Development Kits) accelerate iOS development by providing pre-built tools and libraries for common functionalities.

### What Are SDKs and Why Use Them?
- **Definition**: SDKs are collections of tools, libraries, and documentation to simplify specific tasks (e.g., analytics, networking).
- **Benefits**:
  - Faster development.
  - Reduced boilerplate code.
  - Access to advanced features (e.g., AR, machine learning).
- **Examples**: Firebase for analytics, Alamofire for networking.

### Popular iOS SDKs and Usage Examples
Below is a table of commonly used SDKs in 2025, with descriptions and example use cases.

| **SDK**                | **Description**                                                                 | **Use Case**                     | **Example Code**                                                                 |
|------------------------|--------------------------------------------------------------------------------|----------------------------------|----------------------------------------------------------------------------------|
| **Firebase**           | Google’s suite for analytics, push notifications, and real-time database.      | Analytics, notifications         | ```swift<br>import FirebaseAnalytics<br>Analytics.logEvent("button_tapped", parameters: ["name": "login"])<br>``` |
| **Alamofire**          | Swift-based HTTP networking library.                                           | API requests                     | ```swift<br>import Alamofire<br>AF.request("https://api.example.com/data").responseDecodable(of: MyData.self) { response in<br>    print(response.result)<br>}<br>``` |
| **SwiftUI**            | Apple’s declarative UI framework.                                              | UI development                   | ```swift<br>import SwiftUI<br>struct ContentView: View {<br>    var body: some View {<br>        Text("Hello, SwiftUI!")<br>    }<br>}<br>``` |
| **Core Data**          | Apple’s framework for persistent data storage.                                | Local data storage               | ```swift<br>let context = persistentContainer.viewContext<br>let entity = NSEntityDescription.insertNewObject(forEntityName: "Task", into: context)<br>``` |
| **ARKit**              | Framework for augmented reality experiences.                                  | AR apps                          | ```swift<br>import ARKit<br>let sceneView = ARSCNView(frame: .zero)<br>sceneView.scene = SCNScene(named: "art.scn")!<br>``` |
| **MapKit**             | Apple’s mapping and location services.                                        | Map-based apps                   | ```swift<br>import MapKit<br>let mapView = MKMapView()<br>mapView.showsUserLocation = true<br>``` |
| **RevenueCat**         | Simplifies in-app purchases and subscriptions.                                | Monetization                     | ```swift<br>import Purchases<br>Purchases.shared.getOfferings { (offerings, error) in<br>    print(offerings?.current)<br>}<br>``` |
| **Lottie**             | Library for rendering vector animations.                                      | Animations                       | ```swift<br>import Lottie<br>let animationView = LottieAnimationView(name: "loading")<br>animationView.play()<br>``` |

### Steps to Integrate an SDK
1. **Choose Dependency Manager**:
   - **Swift Package Manager (SPM)**: Add via Xcode → File → Add Package Dependency.
   - **CocoaPods**: Create a `Podfile` and run `pod install`.
     ```ruby
     platform :ios, '13.0'
     target 'TodoApp' do
       use_frameworks!
       pod 'Alamofire', '~> 5.9'
     end
     ```
2. **Install SDK**:
   - For SPM, enter the GitHub URL (e.g., `https://github.com/Alamofire/Alamofire`).
   - For CocoaPods, run `pod install` and open the `.xcworkspace`.
3. **Configure SDK**:
   - Follow SDK documentation (e.g., Firebase requires `FirebaseApp.configure()` in `AppDelegate`).
   ```swift
   import FirebaseCore

   @main
   class AppDelegate: UIResponder, UIApplicationDelegate {
       func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
           FirebaseApp.configure()
           return true
       }
   }
   ```
4. **Test Integration**:
   - Write unit tests to verify SDK functionality.
   - Monitor logs or analytics dashboards (e.g., Firebase Console).
5. **Handle Dependencies**:
   - Check for version compatibility.
   - Update regularly using `pod update` or SPM’s update feature.

---

## SDK Development with Swift

Developing an SDK in Swift allows you to create reusable, modular code that can be shared across projects or with other developers.

### Introduction to SDK Development
- **Definition**: An SDK is a set of tools, libraries, and APIs designed to enable specific functionality (e.g., analytics, authentication).
- **Why Develop an SDK?**:
  - Encapsulate complex logic for reuse.
  - Provide a clean API for third-party developers.
  - Support modularity in large projects.
- **Swift Advantages**: Strong typing, access control, and Swift Package Manager (SPM) support.

### Step-by-Step SDK Development Process
Let’s build a simple analytics SDK to track user events.

#### Step 1: Create a Framework or Swift Package
1. In Xcode, go to **File → New → Project → Framework** or **Swift Package**.
2. Name it `AnalyticsSDK`.
3. For SPM, create a `Package.swift`:
   ```swift
   // Package.swift
   let package = Package(
       name: "AnalyticsSDK",
       platforms: [.iOS(.v13)],
       products: [
           .library(name: "AnalyticsSDK", targets: ["AnalyticsSDK"])
       ],
       targets: [
           .target(name: "AnalyticsSDK", dependencies: []),
           .testTarget(name: "AnalyticsSDKTests", dependencies: ["AnalyticsSDK"])
       ]
   )
   ```

#### Step 2: Design the Public API
- Use `public` access control for exposed APIs.
- Define clear, type-safe interfaces.
```swift
// AnalyticsSDK.swift
@available(iOS 13.0, *)
public class Analytics {
    public static let shared = Analytics()
    private var events: [String: [String: Any]] = [:]
    
    private init() {}
    
    public func trackEvent(_ name: String, parameters: [String: Any]?) {
        events[name] = parameters
        print("Tracked event: \(name), params: \(parameters ?? [:])")
    }
    
    public func getEvents() -> [String: [String: Any]] {
        return events
    }
}
```

#### Step 3: Add Documentation with DocC
- Use DocC for API documentation.
```swift
/// Tracks user events with optional parameters.
/// - Parameters:
///   - name: The event name (e.g., "button_tapped").
///   - parameters: Optional key-value pairs for event details.
public func trackEvent(_ name: String, parameters: [String: Any]?) {
    events[name] = parameters
    print("Tracked event: \(name), params: \(parameters ?? [:])")
}
```
- Generate documentation: Xcode → Product → Build Documentation.

#### Step 4: Write Tests
- Add unit tests to ensure reliability.
```swift
// AnalyticsSDKTests.swift
import XCTest
@testable import AnalyticsSDK

class AnalyticsSDKTests: XCTestCase {
    func testTrackEvent() {
        let analytics = Analytics.shared
        analytics.trackEvent("button_tapped", parameters: ["button": "login"])
        let events = analytics.getEvents()
        XCTAssertEqual(events["button_tapped"]?["button"] as? String, "login")
    }
}
```

#### Step 5: Package and Distribute
- For SPM, push to a GitHub repository.
- For CocoaPods, create a `.podspec`:
  ```ruby
  Pod::Spec.new do |spec|
    spec.name         = "AnalyticsSDK"
    spec.version      = "1.0.0"
    spec.source       = { :git => "https://github.com/your/AnalyticsSDK.git", :tag => spec.version }
    spec.source_files = "Sources/AnalyticsSDK/**/*"
  end
  ```
- Publish: `pod trunk push AnalyticsSDK.podspec`.

#### Example: Building a Simple Analytics SDK
**Usage**:
```swift
import AnalyticsSDK

Analytics.shared.trackEvent("app_launched", parameters: ["time": Date()])
Analytics.shared.trackEvent("button_tapped", parameters: ["button": "signup"])
// Output: Tracked event: app_launched, params: ["time": 2025-06-21...]
//         Tracked event: button_tapped, params: ["button": "signup"]
```

### Example: Building a Simple Analytics SDK
This SDK tracks events and supports async logging to a server.
```swift
@available(iOS 13.0, *)
public class Analytics {
    public static let shared = Analytics()
    private var events: [String: [String: Any]] = [:]
    
    private init() {}
    
    public func trackEvent(_ name: String, parameters: [String: Any]?) async {
        events[name] = parameters
        // Simulate async server logging
        try? await Task.sleep(nanoseconds: 1_000_000_000) // 1 second
        print("Logged to server: \(name), params: \(parameters ?? [:])")
    }
    
    public func getEvents() -> [String: [String: Any]] {
        return events
    }
}
```

**Usage**:
```swift
Task {
    await Analytics.shared.trackEvent("app_launched", parameters: ["user_id": "123"])
}
```

---

## Memory Management: How to Do It and What to Avoid

Swift uses **Automatic Reference Counting (ARC)** for memory management, but developers must avoid common pitfalls like retain cycles.

### Fundamentals of Memory Management in Swift
- **ARC**: Tracks reference counts and deallocates objects when the count reaches zero.
- **Strong References**: Default behavior; increases reference count.
  ```swift
  class Person {
      var name: String
      init(name: String) { self.name = name }
  }
  
  var person: Person? = Person(name: "Alice") // Reference count: 1
  person = nil // Reference count: 0, deallocated
  ```
- **Weak References**: Do not increase reference count; optional.
- **Unowned References**: Do not increase reference count; non-optional, assumes object exists.
  ```swift
  class Apartment {
      weak var tenant: Person?
  }
  
  class CreditCard {
      unowned let customer: Person
      init(customer: Person) { self.customer = customer }
  }
  ```

### Detecting and Resolving Memory Issues
Memory issues include retain cycles, excessive allocations, and leaks.

#### Retain Cycle Example
```swift
class Parent {
    var child: Child?
}

class Child {
    var parent: Parent?
}

let parent = Parent()
let child = Child()
parent.child = child
child.parent = parent // Retain cycle: neither deallocated
```

**Solution**: Use `weak` or `unowned`.
```swift
class Child {
    weak var parent: Parent?
}
```

#### Closure Capture Issue
```swift
class ViewController: UIViewController {
    var completion: (() -> Void)?
    
    func setup() {
        completion = {
            print(self.view.frame) // Strong reference to self
        }
    }
}
```

**Solution**: Use `[weak self]` or `[unowned self]`.
```swift
completion = { [weak self] in
    print(self?.view.frame ?? .zero)
}
```

### Using Xcode Tools for Memory Management
Xcode provides powerful tools to detect and debug memory issues.

#### Step 1: Instruments
1. Open **Product → Profile** in Xcode to launch Instruments.
2. Choose **Leaks** to detect memory leaks.
   - Look for red markers indicating leaks.
   - Drill down to see the responsible objects.
3. Choose **Allocations** to analyze memory usage.
   - Track object allocations over time.
   - Identify unexpected spikes in memory usage.

**Example**:
- Run Instruments on a view controller with a retain cycle.
- Leaks will highlight the `Parent` and `Child` objects if not using `weak`.

#### Step 2: Memory Graph Debugger
1. Set a breakpoint in Xcode.
2. Click the **Debug Memory Graph** button (cube icon) in the Debug Bar.
3. Inspect the graph for purple arrows indicating retain cycles.
4. Click on objects to see reference chains.

**Example**:
- For the `Parent`-`Child` retain cycle, the graph shows mutual strong references.
- Fix by adding `weak` and re-run to confirm resolution.

#### Step 3: Analyze Memory Usage
- Use **View Memory** in the Debug Navigator to inspect live allocations.
- Monitor heap usage during app execution.

### Common Mistakes to Avoid
- **Unnecessary Strong References**: Always evaluate if `weak` or `unowned` is appropriate.
- **Overusing Singletons**: Limit singleton usage to avoid persistent memory allocation.
  ```swift
  class Singleton {
      static let shared = Singleton() // Persists in memory
      private init() {}
  }
  ```
- **Large Data in Memory**: Use `struct` for large datasets to leverage value semantics.
- **Ignoring Deinit**: Ensure `deinit` is called for classes.
  ```swift
  class MyClass {
      deinit {
          print("Deallocated")
      }
  }
  ```
- **Not Testing Memory**: Always profile with Instruments during development.



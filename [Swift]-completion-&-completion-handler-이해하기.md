<Completion 정복하기!>

[Summary]

Completion에 대한 개괄적 이해

completion은 특정 기능들이 ‘실행된 후’에, 바로 그 기능들이 모두 실행되고 난 시점에서 어떤 또 다른 기능을 실행할 것인지를 정해주는 기능을 한다. 따라서 completion의 argument로는 기능을 하는 function이 들어가게 되며, 이때 swift의 특징 중 하나인 closure가 활용된다. Completion은 function의 argument label로, completion argument로는 function 또는 constant 둘 다가 들어갈 수 있다. 이때 바로 completion의 argument로 쓰이는 그 function 또는 constant를 'argument handler’라 칭한다. 이때 생길 수 있는 의문 중 하나는, completion의 argument 즉 completion handler의 자리에는 무언가 ‘기능'을 하는 function이 들어가야하는데, 어째서function뿐만 아니라 constant 역시도 completion handler가 될 수 있는가이다. 그 이유를 이해하기 위해선 Swift의 closure 개념을 이해하면 된다. Closure는 ‘a self-contained block of functionality’로 closure는 전체 코드 이곳 저곳에 덩어리 째로 pass되거나 사용될 수 있다. closure는 자신이 쓰이고 있는 자리에서 context를 파악하는 능력을 갖고 있다. 이것이 무슨 의미인가 하면, 즉, closure는 자신이 쓰인 자리에서 context를 파악해 closure 자신 안에 구현된 기능들을 수행하기 위해서 필요한 constant와 variable들을 해당 context에서 적절하게 가져오는 능력이 있다.


2) Completion을 완벽히 이해하고 싶다면 먼저 이해하고 있으면 좋을(어야 할...) 개념들

Functions
Closures - Especially, ‘trailing closure’
Wrapping & Unwrapping & Optional Chaining
p.s. 이 개념들은 Swift language guide를 가지고 공부하는 것도 추천한다.


3) 도움받은 사이트 정리
https://docs.swift.org/swift-book/LanguageGuide/Closures.html
https://blog.bobthedeveloper.io/completion-handlers-in-swift-with-bob-6a2a1a854dc4
* https://www.agnosticdev.com/content/how-define-swift-completion-handlers





———— 이하 다혜 개인 짜집기 내용 —————

[Pre-required concepts to understand completion & completion handler]
Functions
Closures
Wrapping & Unwrapping & Optional Chaining

Understanding Trailing Closure

Key point: If you need to pass a closure expression to a function as the function’s final argument and the closure expression is long, it can be useful to write it as a trailing closure instead. A trailing closure is written after the function call’s parentheses, even though it is still argument to the function. When you use the trailing closure syntax, you don’t write the argument label for the closure as part of the function call.


Trailing Closures
If you need to pass a closure expression to a function as the function's final argument and the closure expression is long, it can be useful to write it as a trailing closure instead. A trailing closure is written after the function call's parentheses, even though it is still argument to the function. When you use the trailing closure syntax, you don't write the argument label for the closure as part of the function call.

func someFunctionThatTakesAClosure(closure: () -> Void){
    // function body goes here
}

// Here's how you call this function without using a trailing closure:

someFunctionThatTakesAClosure(closure: {
    // closure's body goes here
})

// Here's how you call this function with a trailing closure instead:

someFunctionThatTakesAClosure() {
    // trailing closure's body goes here
}


Trailing closures are most useful when the closure is sufficiently long that it is not possible to write it inline on a single line. As an example, Swift’s Array type has a map(_: ) method which takes a closure expression as its single argument. The closure is called once for each item in the array, and returns an alternative mapped value (possibly for some other type) for that item. The nature of the mapping and the type of the returned value is left up to the closure to specify.

After applying the provided closure to each array element, the map(_: ) method returns a new array containing all of the new mapped values, in the same order as their corresponding values in the original array.

Here’s how you can use the map(_:) method with a trailing closure to covert an array of Int values into an array of String values. The array [16, 58, 510] is used to create the new array [“OneSix”, “FiveEight”, “FiveOneZero”]:


let digitNames = [
    0: "Zero", 1: "One", 2: "Two", 3: "Three", 4: "Four", 5: "Five", 6: "Six", 7: "Seven", 8: "Eight", 9: "Nine"]
let numbers = [16, 58, 510]


The code above creates a dictionary of mappings between the integer digits and English-language versions of their names. It also defines an array of integers, ready to be converted into strings.

You can now use the numbers array to create an array of String values, by passing a closure expression to the array’s map(_: ) method as a trailing closure:

let strings = numbers.map { (number) -> String in
    var number = number
    var output = ""
    repeat {
        output = digitNames[number % 10]! + output
        number /= 10
    } while number > 0
    return output
}
// strings is inferred to be of type [String]
// its value is ["OneSix", "FiveEight", "FiveOneZero"]


The map(_: ) method calls the closure expression once for each item in the array. You do not need to specify the type of the closure’s input parameter, number, because the type can be inferred from the values in the array to be mapped.

In this example, the variable number is initialized with the value of the closure’s number parameter, so that the value can be modified within the closure body. (The parameters to functions and closures are always constants.) The closure expression also specifies a return type of String, to indicate the type that will be stored in the mapped output array.

The closure expression builds a string called output each time it is called. It calculates the last digit of number by using the remainder operator (number % 10), and uses this digit to look up an appropriate string in the digitNames dictionary. The closure can be used to create a string representation of any integer greater than zero.

* The call to the digitNames dictionary’s subscript is followed by an exclamation mark (!), because dictionary subscripts return an optional value to indicate that the dictionary lookup can fail if the key does not exist. In the example above, it is guaranteed that number % 10 will always be a valid subscript key for the digitNames dictionary, and so an exclamation mark is used to force-unwrap the String value String value stored in the subscript’s optional.

The string retrieved from the digitNames dictionary is added to the front of output, effectively building a string version of the number in reverse. (The expression number % 10 gives a value of 6 for 16, 8 for 58, and 0 for 510.)

The number variable is then divided by 10. Because it is an integer, it is rounded down during the division, so 16 is added to the output array by the map(_: ) method.

The use of trailing closer syntax in the example above neatly encapsulates the closure’s functionality immediately after the function that closure supports, without needing to wrap the entire closure within the map(_: ) method’s outer parentheses.


2. Understanding Completion Handler (https://blog.bobthedeveloper.io/completion-handlers-in-swift-with-bob-6a2a1a854dc4)


Assume the user is updating an app while using it. You definitely want to notify the user when it is done. You possibly want to pop up a box that says,“Congratulations, now, you may fully enjoy!”



Based on my expansive vocabulary list, completion handlers stand for,
Do stuff when things have been done
Today, we are going to focus on the word, stuff. Most beginners do not know how to create a completion handler block. I don’t blame you since I was a zombie for a significant portion of my life. Let’s get real. 🕶




Completion specifies what should be done when things have been done!


<How to define complete handler>

https://www.agnosticdev.com/content/how-define-swift-completion-handlers

e.g.


func completionHandler(value: Int) {
    print("Function completion handler value: \(value)")
}

completionHandler(value: 5)

func computeValue(start: Int, completion: (Int) -> Void) {
    
    var start = start
    for _ in 1...100 {
        start += 1
    }
    completion(start) // the parameter 'start' here will be the argument of the function which is called as an argument fot the function computeValue.
}

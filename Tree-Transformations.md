# Traversing & Transforming Trees

PIG generates four different types of tree traversals for performing various tasks. Each is described in the
sub-headings of this section.

For the examples below we will use an `enhanced_calculator_ast`. This is like the `calculator_ast` from before but also
includes a `let` and `variable` expressions.

```ion
(define enhanced_calculator_ast
        (domain
            (sum expr
                 (lit value::int)
                 (binary op::operator left::expr right::expr)
                 (let name::symbol value::expr body::expr)
                 (variable name::symbol) 
             )

            (sum operator (plus) (minus) (times) (divide) (modulo))
        )
)
```

## VisitorTransform

The PIG-generated `VisitorTransform` base classes are by far the most commonly used type of tree traversal. Using a
`VisitorTransform`, it is possible to implement many kinds of compiler optimizations, static type inference, expression
normalization, and syntactic de-sugaring.

By default, every type domain gets one `VisitorTransform` class which can be used to effectively perform a deep copy of
the input tree. Functions of the `VisitorTransform` may be overridden by derived classes to customize how these copies
of are made, allowing for trees to be manipulated in a variety of ways.  In reality, the `VisitorTransform` does not
actually copy all nodes of the tree--only the modified nodes and their parent nodes are replaced.   (This is possible
because PIG-generated nodes are always immutable.)`

The example below shows how to perform constant folding with our `enhanced_calculator_ast`:

```kotlin
// TODO!!  For now, please search for examples in the pig-tests sub-project.
```

### Permuted Domains and Cross-Domain `VisitorTransform`s

TODO...  For now, please search for examples in the pig-tests sub-project.

## Visitor

Plain visitors are most useful for performing simple semantic checks or validation of type domain instances, but are 
not usually very useful for performing most *transformations* of trees into some other types of data.

Every PIG-generated `Visitor` class receives one `visit*` and `walk*` function.

This is different from the typical visitor pattern in that the `walk*` functions reside on the `Visitor` class and
*not* on the classes for each node. This allows for the `walk*` functions to be customized as needed, for example, if
the traversal order needs to be modified, of custom logic needs to be applied between child nodes.

An example visitor for the `enhanced_calculator_ast` domain resides below.

```kotlin
open class Visitor : DomainVisitorBase() {
    // Sum Type: Expr
    protected open fun visitExpr(node: EnhancedCalculatorAst.Expr) {}
    protected open fun visitExprLet(node: EnhancedCalculatorAst.Expr.Let) {}
    protected open fun visitExprVariable(node: EnhancedCalculatorAst.Expr.Variable) {}
    protected open fun visitExprLit(node: EnhancedCalculatorAst.Expr.Lit) {}
    protected open fun visitExprBinary(node: EnhancedCalculatorAst.Expr.Binary) {}

    // Walk Functions

    // Sum Type: Expr
    open fun walkExpr(node: EnhancedCalculatorAst.Expr) {
        // Calls visitExpr
        visitExpr(node)

        // Dispatch to walkExpr* function for specific variant of the `expr` sum type.
        when (node) {
            is EnhancedCalculatorAst.Expr.Let -> walkExprLet(node)
            is EnhancedCalculatorAst.Expr.Variable -> walkExprVariable(node)
            is EnhancedCalculatorAst.Expr.Lit -> walkExprLit(node)
            is EnhancedCalculatorAst.Expr.Binary -> walkExprBinary(node)
        }
    }

    open fun walkExprLet(node: EnhancedCalculatorAst.Expr.Let) {
        // calls `visitExprLet`
        visitExprLet(node)

        // calls `walk*` for each child node
        walkSymbolPrimitive(node.name)
        walkExpr(node.value)
        walkExpr(node.body)
        walkMetas(node.metas)

    }

    open fun walkExprVariable(node: EnhancedCalculatorAst.Expr.Variable) {
        /* calls visitExprVariable, then walkExpr for each child node. */
    }

    // And so on for all expr variants...

    // Sum Type: `operator` was removed for brevity.  Like `expr`, the `operator` sum type gets
    // one visitOperator and walkOperator function, and for each of its variants: one visitOperator*
    // and one walkOperator* function variants, just like `expr` does.
}
```

### Visitor Example

The simple example below (using the `enhanced_calculator_ast` type domain from a previous example) shows how to prevent
certain names from being used as variables:

```kotlin 
class VariableThatShallNotBeNamedValidator : EnhancedCalculatorAst.Visitor() {
    override fun visitExprLet(node: EnhancedCalculatorAst.Expr.Let) {
        if(node.name.text == "voldemort") {
            error("A variable was named after he who shall not be named.")
        }
    }
}

val x = EnhancedCalculatorAst.build {
    // let voldemort = 42 in 43
    let("voldemort", lit(42), lit(43))
}

val validator = VariableThatShallNotBeNamedValidator()
validator.walkExpr(x) // <-- throws IllegalStateException("A variable was named...")
```

## VisitorFold

Each type domain gets a class named `VisitorFold<T>`, implementations of which are often used to extract data from trees
either in list or aggregate form. This is similar to a
[functional fold](https://en.wikipedia.org/wiki/Fold_(higher-order_function)) except that it applies to every single
node of a tree instead of to the items in a collection.

A `VisitorFold<T>` implementation is similar in structure to the visitors described in the previous section, but each
`visit*` and `walk*` function has a second argument: the accumulator. The `T` type argument is the type of the
accumulator.

```kotlin
open class VisitorFold<T> : DomainVisitorFoldBase<T>() {
    // Sum Type: Expr
    open protected fun visitExpr(node: EnhancedCalculatorAst.Expr, accumulator: T): T = accumulator
    open protected fun visitExprLit(node: EnhancedCalculatorAst.Expr.Lit, accumulator: T): T = accumulator
    open protected fun visitExprBinary(node: EnhancedCalculatorAst.Expr.Binary, accumulator: T): T = accumulator
    open protected fun visitExprLet(node: EnhancedCalculatorAst.Expr.Let, accumulator: T): T = accumulator
    open protected fun visitExprVariable(node: EnhancedCalculatorAst.Expr.Variable, accumulator: T): T = accumulator

    // Sum Type: Expr
    open fun walkExpr(node: EnhancedCalculatorAst.Expr, accumulator: T): T {
        // Calls visitExpr 
        val current = visitExpr(node, accumulator)

        // Dispatch to walkExpr* function for specific variant of the `expr` sum type.
        return when (node) {
            is EnhancedCalculatorAst.Expr.Lit -> walkExprLit(node, current)
            is EnhancedCalculatorAst.Expr.Binary -> walkExprBinary(node, current)
            is EnhancedCalculatorAst.Expr.Let -> walkExprLet(node, current)
            is EnhancedCalculatorAst.Expr.Variable -> walkExprVariable(node, current)
        }
    }

    open fun walkExprBinary(node: EnhancedCalculatorAst.Expr.Binary, accumulator: T): T {
        var current = accumulator
        current = visitExprBinary(node, current)
        current = walkOperator(node.op, current)
        current = walkExpr(node.left, current)
        current = walkExpr(node.right, current)
        current = walkMetas(node.metas, current)
        return current
    }

    // And so on for all expr variants...    

    // Generated code for the `operator` sum type was removed for brevity.  Like `expr`, the `operator` sum type gets
    // one `visitOperator` and `walkOperator` function, and each of its variants also gets one `visitOperator*` and
    // one `walkOperator*` function.
}
```

### VisitorFold Example

The example below returns a list of all variables defined in an `enhanced_calculator_ast`:

```kotlin
class VariableFinder : EnhancedCalculatorAst.VisitorFold<List<String>>() {
    override fun visitExprLet(node: EnhancedCalculatorAst.Expr.Let, accumulator: List<String>): List<String> =
        accumulator + listOf(node.name.text)
}

// This expression declares two variables, 'meaning_of_life' and 'zaphod'.
val x = EnhancedCalculatorAst.build {
    let(
        name = "meaning_of_life",
        value = lit(42),
        body = let(
            name = "zaphod",
            value = lit(43),
            body = binary(plus(), variable("meaning_of_life"), variable("zaphod"))
        )
    )
}

val finder = VariableFinder()
val foundVariables = finder.walkExpr(x, emptyList())

println(foundVariables)
// prints:
// [meaning_of_life, zaphod]
```

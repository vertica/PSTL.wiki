# Service Loaders

PSTL provides multiple service loaders to enable simple runtime extensibility. Service loaders provided by PSTL follow the standard java service loader pattern. If you are not familiar with Java's service loader pattern, feel free to browse the [javadocs][1].

## Function Registration

The `FunctionRegistration` interface allows users to provide additional spark-sql catalyst expressions at runtime. All instances of `FunctionRegistration` on PSTL's classpath when launching a job will automatically be registered in the `FunctionRegistry` on the underlying `SparkSession`. A single instance of `FunctionRegistration` can register multiple functions, so you typically only need to define one per logical package.

Let's take a look at the interface:

~~~scala
trait FunctionRegistration {
  def functions(): Seq[(String, (ExpressionInfo, FunctionBuilder))]
}
~~~

Though the return type may look a little alien, there are helper functions within `FunctionRegistryPrivateMethods` which greatly simplify "registering" functions. A common pattern to make life simple when providing additional catalyst expressions follows:

1. Annotate your expression class with `ExpressionDescription`. Provide usage semantics in the annotation field(s).
2. Import `FunctionRegistryPrivateMethods.expression` or call it directly for each function you wish to register.

Let's take a look at an example:

~~~scala
@ExpressionDescription(
  usage = "_FUNC_() - returns a custom value based on ...",
  extended = """
    Examples:
      > SELECT _FUNC_();
      // output example
  """
)
case class MyCustomUnaryExpression(child: Expression) extends UnaryExpression {
  // expression implementation ...
}

class MyLibraryFunctionRegistration extends FunctionRegistration {
  import FunctionRegistryPrivateMethods._

  override def functions(): Seq[(String, (ExpressionInfo, FunctionBuilder))] =
    expression[MyCustomUnaryExpression]("my_custom_function") :: Nil
}
~~~

At this point, all that's left to do is provide the necessary META-INF/services file for integration with java's service loader. Once packaged, simply deploy your jar into PSTL's library directory and `my_custom_function` will become available to all users in their job definitions. Alternatively, deploy your jar into the `spark_jars` directory for a specific job if you only want `my_custom_function` available to a specific job, rather than all users/jobs in a specific environment.

[1]: https://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html 
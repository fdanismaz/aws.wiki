# Problem Definition
There may be cases where you want to deploy just some part of a lambda function to AWS instead of the entire jar file with all its dependencies. Or you may want to decrease the lambda deployment time. In that case, Lambda Layers is just what you are looking for.

Suppose you have implemented a java application with Maven and deployed as lambda function to AWS. Suppose that your application has a dependency on some other java Maven library of yours. 

You just want to put a new version of your dependency and want your Lambda Function to be updated. Well, that's possible when you use Lambda Layers.

# How To
1. Create a new layer
2. Upload zip file. Pay attention that all the jars need to be inside the "java/lib" folder.
3. Don't forget to add compatible runtimes to your layer
4. Save your layer
5. Add a new layer to your Lambda Function
6. Select your layer
You're done!

Notice that a lambda function can have up to 5 layers.

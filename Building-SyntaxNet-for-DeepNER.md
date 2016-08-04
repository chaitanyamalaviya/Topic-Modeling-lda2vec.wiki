Building SyntaxNet...

0. Dependencies: numPy, bazel, swig, protobuf, asciitree
1. https://github.com/tensorflow/models/tree/master/syntaxnet - Follow installation steps and run build tests with bazel
2. Issues encountered with passing bazel tests:
   2.1 Compatible Bazel installation -> Version0.2.2b = bazel-0.2.2b-installer-darwin-x86_64.sh
       http://stackoverflow.com/questions/37804158/syntaxnet-bazel-test-failed
   2.2 gcc ram expand with local resources 
       bazel test --local_resources 2048,2.0,1.0 --genrule_strategy=standalone syntaxnet/... util/utf8/...
   2.3 DSO Linking error - Used patch: https://github.com/fayeshine/tensorflow/commit/76f6e0a184b7d98a0eb9ae84670b45802a2116c5
   2.4 swig: command not found
       - Change swig path to virtualenv installation directory /env/bin/swig 
       - Set SWIG_LIB env variable to installation directory /swig-3.0.10/Lib/ so it can find swig.swg & python.swg files

Finally works!
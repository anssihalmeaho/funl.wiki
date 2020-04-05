# Namespaces
Namespace defines scope in which symbols are visible. Namespaces can be on "global" level (module level) and also in function/procedure level (each function/procedure is namespace of its own).
Global level namespace is defined like:

    ns <SYMBOL>
      <import-definition / let-definition>
      <import-definition / let-definition>
      ...
    endns


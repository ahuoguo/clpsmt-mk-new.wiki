See [#2](https://github.com/ahuoguo/clpsmt-mk-new/pull/2) for discussions on running Hoare Logic on minikanren


The `arithmetic.scm` abstracted to minikanren level is definitely slower than throwing it to SMT level
```scheme
;; (load "mk.scm")
;; (load "smt.scm")
;; (load "z3-driver.scm")
;; (load "test-check.scm")

(load "hoare.scm")

(time (run 1 (q) (proveo `(= x ,(int 1))
                             q
                             `(= x ,(int 1000000000)
                               ))))
```
takes minutes (~4) in `verifyo` but is computed instantly in SMT solvers
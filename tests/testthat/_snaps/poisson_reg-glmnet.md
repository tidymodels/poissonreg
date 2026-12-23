# model errors on missing penalty value

    Code
      fit(set_engine(poisson_reg(), "glmnet"), mpg ~ ., data = mtcars[-(1:4), ])
    Condition
      Error in `translate()`:
      x For the glmnet engine, `penalty` must be a single number (or a value of `tune()`).
      ! There are 0 values for `penalty`.
      i To try multiple values for total regularization, use the tune package.
      i To predict multiple penalties, use `multi_predict()`.

# predict() errors with multiple penalty values

    Code
      predict(fit(set_engine(poisson_reg(penalty = 0.1), "glmnet"), mpg ~ ., data = mtcars[
        -(1:4), ]), mtcars[-(1:4), ], penalty = 0:1)
    Condition
      Error in `predict()`:
      ! `penalty` should be a single numeric value.
      i `multi_predict()` can be used to get multiple predictions per row of data.

# multi_predict() errors with wrong type

    Code
      multi_predict(mod, mtcars, type = "class")
    Condition
      Error in `multi_predict()`:
      ! `type` must be one of "numeric" or "raw", not "class".

---

    Code
      multi_predict(mod, mtcars, type = "conf_int")
    Condition
      Error in `multi_predict()`:
      ! `type` must be one of "numeric" or "raw", not "conf_int".

---

    Code
      multi_predict(mod, mtcars, type = c("numeric", "raw"))
    Condition
      Error in `multi_predict()`:
      ! `type` must be a single string or `NULL`.


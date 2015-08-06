Accelerate
==========

```Haskell
-- Naive2.hs
-- | Calculate accelerations on these particles in a naïve O(n^2) way.
--
--   This maps a _sequential_ reduction to get the total contribution for this
--   body from all other bodies in the system.
--
calcAccels :: Exp R -> Acc (Vector PointMass) -> Acc (Vector Accel)
calcAccels epsilon bodies
  = let move body       = A.sfoldl (\acc next -> acc .+. accel epsilon body next)
                                   (vec 0)
                                   (constant Z)
                                   bodies
    in
    A.map move bodies
```

Lift
====

https://bitbucket.org/cdubach/apart/src/396a0395bb5064712cba479f11d5ba55690f2da9/src/test/opencl/generator/TestBenchmark.scala?at=master#TestBenchmark.scala-198

```Scala
    val N = Var("N")

    val function = fun(
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      Float,
      Float,
      (x, y, z, velX, velY, velZ, mass, espSqr, deltaT) =>
        MapGlb(fun(x1y1z1 =>

            toGlobal(MapSeq(id))

          o ReduceSeq(reduce, (0.0f, 0.0f, 0.0f))

          o toLocal(MapSeq(fun(x2y2z2 =>
              calcAcc(Get(x1y1z1, 0), Get(x1y1z1, 1), Get(x1y1z1, 2),
                      Get(x2y2z2, 0), Get(x2y2z2, 1), Get(x2y2z2, 2),
                      Get(x2y2z2, 6), espSqr))))
                $ Zip(x, y, z, velX, velY, velZ, mass)

        )) $ Zip(x, y, z, velX, velY, velZ, mass)
    )
```
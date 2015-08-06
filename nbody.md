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
val calcAcc =
      UserFun("calcAcc",
              Array("x1", "y1", "z1", "x2", "y2", "z2", "mass2", "espSqr"),
              """|{
                |  float4 r = (x1 - x2, y1 - y2, z1 - z2, 0.0f);
                |  float distSqr = r.x + r.y + r.z;
                |  float invDist = 1.0f / sqrt(distSqr + espSqr);
                |  float invDistCube = invDist * invDist * invDist;
                |  float s = invDistCube * mass2;
                |  Tuple acc = {s * r.x, s * r.y, s * r.z};
                |  return acc;
                |}
                | """.stripMargin,
              Seq(Float, Float, Float, Float, Float, Float, Float, Float),
              TupleType(Float, Float, Float))

    val reduce =
      UserFun("reduce",
              Array("x", "y"),
              "{ Tuple t = {x._0 + y._0, x._1 + y._1, x._2 + y._2}; return t;}",
              Seq(TupleType(Float, Float, Float),
                  TupleType(Float, Float, Float)),
              TupleType(Float, Float, Float))

    val idT3 = UserFun("id", "x", "{ return x; }",
                       TupleType(Float, Float, Float),
                       TupleType(Float, Float, Float))

    val N = Var("N")

    val function =
      fun(
        ArrayType(Float, N),
        ArrayType(Float, N),
        ArrayType(Float, N),
        ArrayType(Float, N),
        Float,
        (x, y, z, mass, espSqr) =>
          MapGlb(fun(x1y1z1 =>

            toGlobal(MapSeq(idT3))

            o ReduceSeq(reduce, (0.0f, 0.0f, 0.0f))

            o toLocal(MapSeq(fun(x2y2z2 =>
                calcAcc(Get(x1y1z1, 0), Get(x1y1z1, 1), Get(x1y1z1, 2),
                        Get(x2y2z2, 0), Get(x2y2z2, 1), Get(x2y2z2, 2),
                        Get(x2y2z2, 3), espSqr))))

            $ Zip(x, y, z, mass)

          )) $ Zip(x, y, z, mass)
    )
```
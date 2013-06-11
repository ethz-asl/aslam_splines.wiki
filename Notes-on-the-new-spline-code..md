# Concepts
## Configuration objects
"Configuration" objects encode the hierarchy of manifold types. For example `UnitQuaternionManifoldConf` is derived from `LieGroupConf`, which is derived from `DiffManifoldConf`.

Every differentiable manifold is a specialization of `DiffManifold<>` with the first template parameter a "Configuration" object.

This allows code sharing between types within a hierarchy. For example, the general exponential map for Lie Groups can be defined in terms of the exponential map at identity. Therefore, `UnitQuaternion`s only have to implement the exponential map at identity. The general exponential map is implemented in terms of this in the `DiffManifold<LieGroupConf>`

The second template parameter is used to implement the ["Curiously Recurring Template Pattern" (CRTP)](http://en.wikipedia.org/wiki/Curiously_recurring_template_pattern)

Here is an example:


https://github.com/ethz-asl/aslam_nonparametric_estimation/blob/master/bsplines/include/bsplines/manifolds/UnitQuaternionManifold.hpp#L26-L27
```
template <typename TScalar, typename TConfigurationDerived >
class DiffManifold< UnitQuaternionManifoldConf<TScalar>, TConfigurationDerived> : public DiffManifold<typename UnitQuaternionManifoldConf<TScalar>::ParentConf, TConfigurationDerived> {
...
}
```
The parameter `TConfigurationDerived` is for the CRTP, but the class inherits from `DiffManifold< Conf::ParentConf >`. This adds the hierarchy to the real, instantiated class.

Configuration objects could store data (for example, dimensions of the state), but they generally don't.

## Differentiable Manifolds
Specialized instantiations of DiffManifold< >

## B-splines on Differentiable Manifolds
The design of this matches the design of the above. `DiffManifoldBSplines` are templated on `DiffManifoldBSplineConf` objects.

For the user, there are helper classes. For example:
```
template <int ISplineOrder = Eigen::Dynamic, typename TTimePolicy = DefaultTimePolicy, typename TScalar = double>
class UnitQuaternionBSpline {
public:
  typedef UnitQuaternionBSplineConfiguration<manifolds::UnitQuaternionManifoldConf<TScalar>, ISplineOrder, TTimePolicy> CONF;
  typedef typename CONF::BSpline TYPE;
};
```
and to use it, do:
```
UnitQuaternionBSpline< 4 >::TYPE myFourthOrderQuatBSpline;
/// do work.
```

To evaluate a B-Spline, you have to get an evaluator (at a certain time) and then you can 
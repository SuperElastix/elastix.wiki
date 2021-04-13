## Main citations ##

If you use `elastix` anywhere we would appreciate if you cite the following articles:

- S. Klein, M. Staring, K. Murphy, M.A. Viergever and J.P.W. Pluim, "elastix: a toolbox for intensity based medical image registration," IEEE Transactions on Medical Imaging, vol. 29, no. 1, pp. 196 - 205, January 2010. [download](https://elastix.lumc.nl/marius/publications/2010_j_TMI.php) [doi](http://dx.doi.org/10.1109/TMI.2009.2035616) [citations](https://scholar.google.nl/scholar?oi=bibs&hl=en&cites=8050482836954489563&as_sdt=5)

- D.P. Shamonin, E.E. Bron, B.P.F. Lelieveldt, M. Smits, S. Klein and M. Staring, "Fast Parallel Image Registration on CPU and GPU for Diagnostic Classification of Alzheimer’s Disease", Frontiers in Neuroinformatics, vol. 7, no. 50, pp. 1-15, January 2014. [download](https://elastix.lumc.nl/marius/publications/2014_j_FNI.php) [doi](http://dx.doi.org/10.3389/fninf.2013.00050) [citations](https://scholar.google.nl/scholar?oi=bibs&hl=en&cites=2065624703026234179&as_sdt=5)

The reference for `SimpleElastix` is
- K. Marstal, F. Berendsen, M. Staring and S. Klein, "SimpleElastix: A user-friendly, multi-lingual library for medical image registration," International Workshop on Biomedical Image Registration (WBIR), IEEE Conference on Computer Vision and Pattern Recognition Workshops, pp. 574 - 582, July 2016. [download](https://elastix.lumc.nl/marius/publications/2016_c_WBIRa.php) [doi](http://dx.doi.org/10.1109/CVPRW.2016.78) [citations](https://scholar.google.nl/scholar?oi=bibs&hl=nl&cites=13590284157233640890&as_sdt=5)

## `elastix` components ##

Many of the `elastix` components were published in scientific journals. If you are using them, here you can find the appropriate citation:

<table>
<tr><th><code>elastix</code> setting</th><th>Citation</th><tr>

<tr><td colspan="2">The stochastic gradient descent optimisation routine</td></tr>
<tr><td>
  <code>(Optimizer "StandardGradientDescent")</code><br>
  <code>(ImageSampler "Random")</code> or <code>(ImageSampler "RandomSparseMask")</code> or <code>(ImageSampler "RandomCoordinate")</code><br>
  <code>(NewSamplesEveryIteration "true")</code><br>
  See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classitk_1_1StandardGradientDescentOptimizer.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1StandardGradientDescent.html">here</a>.
</td>
<td>Stefan Klein, Marius Staring and Josien P.W. Pluim, "Evaluation of Optimization Methods for Nonrigid Medical Image Registration using Mutual Information and B-splines," IEEE Transactions on Image Processing, vol. 16, no. 12, pp. 2879 - 2890, December 2007. <a href="http://dx.doi.org/10.1109/TIP.2007.909412">download</a></td>
</tr>

<tr><td colspan="2">The rigidity penalty term</td></tr>
<tr><td>
  <code>(Metric "SimilariyMetricOfChoice" "TransformRigidityPenalty")</code><br>
  See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classitk_1_1TransformRigidityPenaltyTerm.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1TransformRigidityPenalty.html">here</a>.
</td>
<td>Marius Staring, Stefan Klein and Josien P.W. Pluim, "A Rigidity Penalty Term for Nonrigid Registration," Medical Physics, vol. 34, no. 11, pp. 4098 - 4108, November 2007. <a href="http://dx.doi.org/10.1118/1.2776236">download</a></td>
</tr>

<tr><td colspan="2">Higher order mutual information, implemented with <i>k</i>-nearest neighbour graphs</td></tr>
<tr><td>
  <code>(Metric "KNNGraphAlphaMutualInformation")</code><br>
  <code>(Registration "MultiResolutionRegistrationWithFeatures")</code><br>
  <code>(ImageSampler "MultiInputRandomCoordinate")</code><br>
  See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classitk_1_1KNNGraphAlphaMutualInformationImageToImageMetric.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1KNNGraphAlphaMutualInformationMetric.html">here</a>.
</td>
<td>M. Staring, U.A. van der Heide, S. Klein, M.A. Viergever and J.P.W. Pluim, "Registration of Cervical MRI Using Multifeature Mutual Information," IEEE Transactions on Medical Imaging, vol. 28, no. 9, pp. 1412 - 1421, September 2009. <a href="https://elastix.lumc.nl/marius/publications/2009_j_TMI_b.php">download</a></td>
</tr>

<tr><td colspan="2">The adaptive stochastic gradient descent (ASGD) optimisation method</td></tr>
<tr><td>
  <code>(Optimizer "AdaptiveStochasticGradientDescent")</code><br>
  <code>(ImageSampler "Random")</code> or <code>(ImageSampler "RandomSparseMask")</code> or <code>(ImageSampler "RandomCoordinate")</code><br>
  <code>(NewSamplesEveryIteration "true")</code><br>
  See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classitk_1_1AdaptiveStochasticGradientDescentOptimizer.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1AdaptiveStochasticGradientDescent.html">here</a>.
</td>
<td>S. Klein, J.P.W. Pluim, and M. Staring, M.A. Viergever, "Adaptive stochastic gradient descent optimisation for image registration," International Journal of Computer Vision, vol. 81, no. 3, pp. 227-239, 2009. <a href="http://dx.doi.org/10.1007/s11263-008-0168-y">download</a></td>
</tr>

<tr><td colspan="2">The cyclic version of the BSplineTransform, the VarianceOverLastDimensionMetric or the BSplineStackTransform</td></tr>
<tr><td>
  <code>(Transform "BSplineTransform")</code> with <code>(UseCyclicTransform "true")</code> or
  <code>(Transform "BSplineStackTransform")</code> or<br>
  <code>(Metric "VarianceOverLastDimensionMetric")</code><br>
  See also the doxygen documentation for the <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1AdvancedBSplineTransform.html">BSplineTransform</a>, <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1BSplineStackTransform.html">BSplineStackTransform</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1VarianceOverLastDimensionMetric.html">VarianceOverLastDimensionMetric</a>.
</td>
<td>
<a href="http://www.bigr.nl/people/CoertMetz" target="_blank">C.T. Metz</a>, S. Klein, M. Schaap, T. van Walsum and W.J. Niessen, "Nonrigid registration of dynamic medical imaging data using nD+t B-splines and a groupwise optimization approach," Medical Image Analysis, vol. 15, no. 2, pp. 238 - 249, 2011. <a href="https://doi.org/10.1016/j.media.2010.10.003">download</a></td>
</tr>

<tr><td colspan="2">The corresponding point Euclidean distance metric</td></tr>
<tr><td>
  <code>(Metric "CorrespondingPointsEuclideanDistanceMetric")</code><br>
  See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1CorrespondingPointsEuclideanDistanceMetric.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classitk_1_1CorrespondingPointsEuclideanDistancePointMetric.html">here</a>.
</td>
<td>M. Baiker, M. Staring, C.W.G.M. L&ouml;wik, J.H.C. Reiber and B.P.F. Lelieveldt, "Automated Registration of Whole-Body Follow-Up MicroCT Data of Mice," MICCAI, Lecture Notes in Computer Science, vol. 6892, pp. 516 - 523, 2011. <a href="https://elastix.lumc.nl/marius/publications/2011_c_MICCAIb.php">download</a></td>
</tr>

<tr><td colspan="2">The 2D-3D registration framework</td></tr>
<tr><td>
  <code>(Metric "GradientDifference")</code> or<br>
  <code>(Metric "NormalizedGradientCorrelation")</code> or <br>
  <code>(Metric "PatternIntensity")</code> or <br>
  <code>(ResampleInterpolator "RayCastResampleInterpolator")</code> or <br>
  <code>(Interpolator "RayCastInterpolator")</code> or <br>
  <code>(Optimizer "Powell")</code> or <br>
  <code>(Optimizer "Simplex")</code> or <br>
  See also the doxygen documentation for <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1GradientDifferenceMetric.html">GradientDifference</a>, <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1NormalizedGradientCorrelationMetric.html">NormalizedGradientCorrelation</a>, <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1PatternIntensityMetric.html">PatternIntensity</a>, <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1RayCastResampleInterpolator.html">RayCastResampleInterpolator</a>, <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1RayCastInterpolator.html">RayCastInterpolator</a>, <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1Powell.html">Powell</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1Simplex.html">Simplex</a>.
</td>
<td>
<a href="http://www.linkedin.com/pub/martijn-van-der-bom/14/284/192">I.M.J. van der Bom</a>, "2D-3D Image Registration in Diagnostic and Interventional X-ray Imaging", Utrecht University, The Netherlands, December 2010. <a href="http://dspace.library.uu.nl/handle/1874/188605">download</a>
<br><br>
I.M.J. van der Bom, S. Klein, M. Staring, R. Homan, L.W. Bartels, J.P.W. Pluim, "Evaluation of optimization methods for intensity-based 2D-3D registration in X-ray guided interventions", in: SPIE Medical Imaging: Image Processing, SPIE Press, vol. 7962, pp. 796223-1 - 796223-15, 2011. <a href="http://dx.doi.org/10.1117/12.877655">download</a>
</td>
</tr>

<tr><td colspan="2">Adaptation of the B-spline transform for sliding objects</td></tr>
<tr><td>
  <code>(Transform "MultiBSplineTransformWithNormal")</code><br>
  See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classitk_1_1MultiBSplineDeformableTransformWithNormal.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1MultiBSplineTransformWithNormal.html">here</a>.
</td>
<td>V. Delmon, S. Rit, R. Pinho and D. Sarrut, "Direction dependent B-splines decomposition for the registration of sliding objects", Workshop on Pulmonary Image Analysis, 2011. <a href="http://www.creatis.insa-lyon.fr/site/sites/default/files/delmon2011.pdf">download</a>
<br><br>
V. Delmon, S. Rit, R. Pinho and D. Sarrut, "Registration of sliding objects using direction dependent B-splines decomposition", Physics in Medicine and Biology, vol. 58, no. 5, pp. 1303 - 1314, 2013. <a href="http://dx.doi.org/10.1088/0031-9155/58/5/1303">download</a>
</td>
</tr>

<tr><td colspan="2">Regularization metric based on statistical shape</td></tr>
<tr><td>
  <code>(Metric <some metric> "StatisticalShapePenalty")</code><br>
  See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classitk_1_1StatisticalShapePointPenalty.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1StatisticalShapePenalty.html">here</a>.
</td>
<td>F.F. Berendsen, U.A. van der Heide, T.R. Langerak, A.N.T.J. Kotte and J.P.W. Pluim, "Free-form image registration regularized by a statistical shape model: application to organ segmentation in cervical MR", vol. 117, no. 9, pp. 1119 - 1127, 2013. <a href="http://dx.doi.org/10.1016/j.cviu.2012.12.006">download</a></td>
</tr>

<tr><td colspan="2">Fast automatic step size estimation for the ASGD optimizer</td></tr>
<tr><td>
  <code>(Optimizer "AdaptiveStochasticGradientDescent")</code><br>
  <code>(ASGDParameterEstimationMethod "DisplacementDistribution")</code><br>
  See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classitk_1_1AdaptiveStochasticGradientDescentOptimizer.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1AdaptiveStochasticGradientDescent.html">here</a>.
</td>
<td>Y. Qiao, B. van Lew, B.P.F. Lelieveldt and M. Staring, "Fast Automatic Step Size Estimation for Gradient Descent Optimization of Image Registration", IEEE Transactions on Medical Imaging, vol. 35, no. 2, pp. 391 - 403, 2016. <a href="https://elastix.lumc.nl/marius/publications/2016_j_TMIa.php">download</a></td>
</tr>

<tr><td colspan="2">OpenCL-based components for accelerated registration</td></tr>
<tr><td>
  <code>(Resampler "OpenCLResampler")</code><br>
  See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classitk_1_1GPUResampleImageFilter.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1OpenCLResampler.html">here</a>. And also:<br>
<code>(FixedImagePyramid "OpenCLFixedGenericImagePyramid")</code><br>
<code>(MovingImagePyramid "OpenCLMovingGenericImagePyramid")</code><br>
</td>
<td>D.P. Shamonin, E.E. Bron, B.P.F. Lelieveldt, M. Smits, S. Klein and M. Staring, "Fast Parallel Image Registration on CPU and GPU for Diagnostic Classification of Alzheimer's Disease," Frontiers in Neuroinformatics, vol. 7, no. 50, pp. 1-15, January 2014. <a href="https://elastix.lumc.nl/marius/publications/2014_j_FNI.php">download</a></td>
</tr>

<tr><td colspan="2">Mass-preserving Mean Square Difference metric</td></tr>
<tr><td>
  <code>(Metric "SumSquaredTissueVolumeDifference")</code><br>
  <!-- See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/??">here</a> and <a href="https://elastix.lumc.nl/doxygen/??">here</a>.-->
  <br>This code was contributed by <a href="http://www.people.vcu.edu/~gdhugo/">Geoffrey D. Hugo</a> and his group.
</td>
<td>V. Gorbunova, J. Sporring, P. Lo, M. Loeve, H.A. Tiddens, M. Nielsen and M. de Bruijne, "Mass preserving image registration for lung CT", Medical Image Analysis, vol. 16, no. 4, pp. 786 - 795, 2012. <a href="http://dx.doi.org/10.1016/j.media.2011.11.001">download</a><br>
Y. Yin, E.A. Hoffman and C.L. Lin, "Mass preserving nonrigid registration of CT lung images using cubic B-spline", Medical Physics, vol. 36, no. 9, pp. 4213 - 4222, 2009. <a href="https://doi.org/10.1118/1.3193526">download</a></td>
</tr>

<tr><td colspan="2">Fast recursive implementation of the B-spline transform</td></tr>
<tr><td>
  <code>(Transform "RecursiveBSplineTransform")</code><br>
  <!--See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/classitk_1_1GPUResampleImageFilter.html">here</a> and <a href="https://elastix.lumc.nl/doxygen/classelastix_1_1OpenCLResampler.html">here</a>. And also:<br>--></td>
<td>W. Huizinga, S. Klein and D.H.J. Poot, "Fast Multidimensional B-spline Interpolation Using Template Metaprogramming," 6th International Workshop Biomedical Image Registration (WBIR), pp. 11-20, 2014. <a href="https://doi.org/10.1007/978-3-319-08554-8_2">download</a></td>
</tr>

<tr><td colspan="2">The preconditioned adaptive stochastic gradient descent method (PASGD)</td></tr>
<tr><td>
  <code>(Optimizer "PreconditionedStochasticGradientDescent")</code><br>
  The <code>AdaGrad</code> optimizer was also implemented as part of this paper.
  <!-- See also the doxygen documentation <a href="https://elastix.lumc.nl/doxygen/??">here</a> and <a href="https://elastix.lumc.nl/doxygen/??">here</a>.-->
</td>
<td>Y. Qiao, B.P.F. Lelieveldt, and M. Staring, "An efficient preconditioner for stochastic gradient descent optimization of image registration", IEEE Transactions on Medical Imaging, vol. , no. , pp. , 2019. <a href="https://doi.org/10.1109/TMI.2019.2897943">download</a></td>
</tr>

</table>

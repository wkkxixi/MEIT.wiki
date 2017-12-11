`sh quicktest.sh`

=> apps/rtrace

`show_logo()`([apps/rtrace](https://github.com/wkkxixi/rivuletpy/blob/master/rivuletpy/trace.py)): show rivulet2 welcome message

`crop()`([rivuletpy/utils/io.py](https://github.com/wkkxixi/rivuletpy/blob/master/rivuletpy/utils/io.py)): crop the original image into a smaller one

`tracer = R2Tracer()`([rivuletpy/trace.py](https://github.com/wkkxixi/rivuletpy/blob/master/rivuletpy/trace.py)): to use methods of R2Tracer to do back-tracking

`tracer.trace()`(rivuletpy/trace.py/class R2Tracer): The main entry for Rivulet2

====>`tracer._bimg`: convert original image into binary image

====>`tracer._soma = Soma()`(rivuletpy/soma.py): to use methods of Soma to detect soma

====>`tracer._soma.detect()`(rivuletpy/soma.py/class Soma): to detect soma

=========>`skfmm.distance(bimg, dx=1.1)`(import skfmm): Boundary DT(x) => find soma radius and soma postion (max)

=========>`tracer._soma.simplemask()`(rivuletpy/soma.py/class Soma): make soma binary ball mask

==============>`generate_binary_structure()`(from scipy.ndimage.morphology): for binary dialation

==============>`binary_dilation()`(from scipy.ndimage): make a ball like mask with 2 X somaradius **???**

==============>`logical_and(dialated ballvolume, bimage)`: make the soma mask with the intersection between the ball area and the original binary **???**

====>`tracer._prep()`(rivuletpy/trace.py/class R2Tracer): preparation before backtracking

=========>`binary_dilation(bimg)`(from scipy.ndimage): Dilate bimg by 1(default) to make it less strict for the big gap criteria

=========>`tracer._make_dt()`(rivuletpy/trace.py/class R2Tracer): Make the distance transform

==============>`skfmm.distance(bimg, dx=5e-2)`(import skfmm): Boundary DT(x) => **smaller distance?**

=========>`tracer._fast_marching()`(rivuletpy/trace.py/class R2Tracer):

==============>`_make_speed(dt)`(rivuletpy/trace.py/class R2Tracer): Compute speed image according to DT

==============>`skfmm.travel_time(marchmap, speed image, dx=5e-3)`(import skfmm): here soma is -1 the rest are 1**???** compute the timemap

=========>`tracer._make_grad()`(rivuletpy/trace.py/class R2Tracer):Get the gradient of the Time-crossing map

==============>`tracer._dist_gradient()`(rivuletpy/trace.py/class R2Tracer): Compute each point's gradient based on travel time **???**

==============>`RegularGridInterpolator()`: **???**

====>`tracer._iterative_backtrack()`(rivuletpy/trace.py/class R2Tracer): start backtracking

=========>`swc = SWC(self._soma)`(rivuletpy/swc.py/class SWC): initialize swc with soma info

=========>`swc.add()`(rivuletpy/swc.py/class SWC): push soma info into swc **???**

=========>`tqdm()`(from tqdm import tqdm): processing bar

=========>**Loop when coverage < target (0.98)**

==============>`tracer._update_coverage()`(rivuletpy/trace.py/class R2Tracer): update coverage

==============>`script <- _tt.argmax()`: find the remaining geodesic furthest point on foreground time-crossing-map

==============>`branch = R2Branch()`(rivuletpy/trace.py/class R2Branch): start tracing new branch

==============>`branch.add()`(rivuletpy/trace.py/class R2Branch): make source node (radius:1) the head of the branch

==============>**Loop for 1 back-tracking iteration(this branch) ; do some check**

===================>`tracer._step(branch)`(rivuletpy/trace.py/class R2Tracer): back tracking new point

========================>`rk4()`(rivuletpy/trace.py): compute the new point

========================>`branch.update()`(rivuletpy/trace.py/class R2Branch): update the branch info

=============================>`estimate_radius()`(rivuletpy/trace.py): compute the radius of new point

=============================>`branch.add()`(rivuletpy/trace.py/class R2Branch): add the new point to the branch

===================>`if not inbound() -> branch.slice()`(rivuletpy/trace.py -> rivuletpy/trace.py/class R2Branch): if the new point is not inbound, drop it

===================>`reset_gap()`(rivuletpy/trace.py/class R2Branch): if gap so far is not large, then reset gap

===================>`branch.is_stucked()`(rivuletpy/trace.py/class R2Branch): if not moved for 15 iterations, break the loop

===================>`swc.match()`(rivuletpy/swc.py/class SWC): if this new point is traced already, find the closest ground truth node and break the loop

==============>**End of inner loop**

==============>`tracer._erase(branch)`(rivuletpy/trace.py/class R2Tracer): mark this branch as traced from the timemap

==============>`swc.add_branch()`(rivuletpy/swc.py/class SWC): if decided, add this branch to swc

=========>**End of outer loop**

====>`swc.prune()`(rivuletpy/swc.py/class SWC): discard the unconnected branches

=========>`swc._prune_unreached()`(rivuletpy/swc.py/class SWC): Only keep the largest connected component

=========>`swc._prune_leaves()`(rivuletpy/swc.py/class SWC): prune leaves if they are too short or they have low confidence

====>`swc.reset()`(rivuletpy/swc.py/class SWC): Pad and re-scale swc back to the original space

====>`swc.save()`(rivuletpy/swc.py/class SWC): save the swc file

=========>`saveswc()`(rivuletpy/utils/io.py): write data to swc file


        
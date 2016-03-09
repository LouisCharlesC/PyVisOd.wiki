# In apply_inv_tf
* Linear interpolation should be done to compute the cur_tf.
* There should not be any np.repeat, if repeat is needed, it means that the reshaping into a [-1,1] vector happened too soon.
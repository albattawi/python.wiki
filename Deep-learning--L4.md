# Q1
From source code follow instruction as needed ,first use set_image_data_format() to be compatible with keras version: 2.4.3 and 'channel_list'
#channels last: image will be represented as 3D array and last channel will indicate the color.
#channels First.: image will be represented as 3D array and first channel will indicate the color.
#K.set_image_dim_ordering('th'),load data , normalize inputs from 0-255 to 0.0-1.0.Build New Model with a requirements,after that Compile model,fit the model, Finaly evaluation of the model.the acc show in pic when itake 1 epoch & when i take 5 epoch.
save the model output results to h5 file withe name model because take long time to running.

## Q2 
 predict the first 4 image of the test data,with using loop print the predicate, show the image & print the title for the first four images.as show in document image



### Q3
Visualize Loss and Accuracy using the history object(plot accuracy,valid acc,loss,valid loss)

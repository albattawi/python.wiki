# Q1
After i used the history object in the source code,I plotted the loss and accuracy for both training data and validation data.it appeared for me the accuracy good given

## Q2 I Ploted one image from test data (test_images), by select one image and save it in image after that plot the image use imshow builtin function.as show in pic-


### Q3
change the number of hidden layer and the activation to sigmoid  and evaluate the accuracy and plotted loss &accuracy and seethe change there's no 
 big different .


####Q4
I Run the same code without scaling the images,with( activation='relu')its appear for me the loss heigher than accuracy(loss: 8.1496 - accuracy: 0.4943 - val_loss: 8.5287 - val_accuracy: 0.4707) but after( i applied the activation= tanh )  the accuracy change became heigher than loss
(loss: 0.0700 - accuracy: 0.9774 - val_loss: 0.0957 - val_accuracy: 0.9705).
# Q1,Q2
In this Q need to Add one more hidden layer to autoencoder .first i putted the size of our encoded representations (encoding_dim = 32),and our input placeholder,encoded representation of the input,"h_encoded1" is the hidden encoded as i added.
decoded is the lossy reconstruction of the input ,i decoded first the h_encoded1 after that i decoded.this is for Q1
Q2 Do the prediction on the test data 
prediction = autoencoder.predict(x_test)
print('Predicte x_test: ',prediction)

# visualize one test data before and after reconstructed
# and let user enter the image number:
all of them shown in the pic-

## Q3,Q4
In Q3 Repeat the question 2 on the denoisening autoencoder after i Declaration of Hidden Layers and Variables,Preparing the input data (MNIST Dataset)( normalize all values between 0 and 1 and we will flatten the 28x28 images into vectors of size 784)
x_train = x_train.astype('float32') / 255.
x_test = x_test.astype('float32') / 255.
x_train = x_train.reshape((len(x_train), np.prod(x_train.shape[1:])))
x_test = x_test.reshape((len(x_test), np.prod(x_test.shape[1:])))
print x_train.shape
print x_test.shape
putted noise_factor = 0.5
Training Autoencoders for 5 epochs:autoencoder.fit(x_train_noisy, x_train,
                epochs=10,
                batch_size=256,
                shuffle=True,
                validation_data=(x_test_noisy, x_test_noisy))
in Q4
fit the autoencoder to get history keys as ['loss', 'accuracy', 'val_loss', 'val_accuracy']
print(history.history.keys())
Draw the accuracy and loss using Matplotlib Plot,Plot the Loss .all of them shown in pic-

### bounce
taked a sample from the test data, which you’ll feed to the autoencoder ,visualize the encoded state using Keract , which allows to visualize activations in neural network layers made with Keras. as shown in pic-

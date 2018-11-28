The CrCNN is a library written in the C++ language and built on top of SEAL 2.3.1 based on the BFV encryption scheme. SEAL can be considered as the "assembly" language of this library since it provides all the primitives to perform calculi on encrypted data. The library mainly leverages `Ciphertext` and `Plaintext` datatypes.

***

`Layers ` The abstract class `Layer` include some of the methods that each derived class must implement, among which the most important one is the forward method that allow to perform the different operations according to the layer in order to compute the predicted class of an input ciphertext3D.
[Figure](https://github.com/barlettacarmen/CrCNN/blob/master/Doc/Img/Layers.pdf) shows which are the implemented layers. For the most computationally intensive layers (i.e., `Convolutional`, `FullyConnected` and `SquareLayer`) there is the possibility to run the forward by splitting the computational load between different threads. The division operation is implemented as a multiplication for the inverse of the
divisor.

***
`CnnBuilder` is the class responsible for encoding a pretrained CNN. Given the file of the pre-trained model and the structure of the network, this class is able to transform each weight of the original model (i.e., of float type) into a `Plaintext` object and thus to initialize each layer in the network. The only requirement is that the saved network has a < key, value > structure where each key represents the name of the layer and the value contains the weights to encode. By using the save/loadPlaintextParameters methods implemented by each layer, the `CnnBuilder` is also able to write and read a previously encoded CNN. It supports the import of a PyTorch CNN’s model converted in `h5` format.

***

`Globals` is a set of functions that contains all the routines for the encryption and decryption of the images and for the setting of the encryption context (i.e., parameters and keys). It is mandatory to set such a context before calling any function related to the CrCNN library. This list collects some of the functions of `Globals`:
* `ciphertext3D encryptImage(vector < float > image, int zd, int xd, int yd)`: this function encrypts an image stored as a vector of floats and returns a reshaped encrypted image of dimensions `xd × yd × zd`. In practice, a pixel (i.e., a slot of the input vector) is first encoded as a polynomial and then transformed into a `Ciphertext`.
* `ciphertext3D encryptAndSaveImage(vector < float > image, int zd, int xd, int yd, string file−name)`: this function performs the same task of `encryptImage`, but it also saves the encrypted image in `file−name`.
* `ciphertext3D loadEncryptedImage(int zd, int xd, int yd, string file−name)`: this function loads a previously encrypted and saved image into a `ciphertext3D` of dimensions` xd × yd × zd`.
* `floatCube decryptImage(ciphertext3D encrypted−image)`: this functions decrypts an than decode (i.e. transforms a polynomial into a number) an encrypted image and then stores it into a cube of floats of the same dimensions of the `ciphertext3D` in input.
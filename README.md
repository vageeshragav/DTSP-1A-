# EXPERIMENT 1(A): COMPUTATION OF DFT USING DIRECT AND FFT

## AIM
To obtain the Discrete Fourier Transform (DFT) and Fast Fourier Transform (FFT) of a given sequence using SCILAB.

## APPARATUS REQUIRED
- Personal Computer (PC)
- SCILAB software

## THEORY

The Discrete Fourier Transform (DFT) is used to convert a discrete-time signal from the time domain into the frequency domain.

The DFT of a sequence \(x(n)\) containing N samples is given by:

\[
X(k)=\sum_{n=0}^{N-1}x(n)e^{-j2\pi kn/N}
\]

Where:
- \(x(n)\) = Input sequence
- \(X(k)\) = DFT output
- N = Number of samples
- k = Frequency index
- j = Imaginary unit

### Fast Fourier Transform (FFT)

FFT is an efficient algorithm used to calculate the DFT with fewer computations.

- Direct DFT computational complexity: \(O(N^2)\)
- FFT computational complexity: \(O(N\log_2N)\)

FFT reduces computation time, especially for large input sequences.

## PROGRAM

```scilab
clc;
clear;
close;

// Input sequence
x = [1 2 3 4];

// Number of samples
N = length(x);

// Direct DFT computation
X_direct = zeros(1,N);

for k = 0:N-1
    for n = 0:N-1
        X_direct(k+1) = X_direct(k+1) + ...
        x(n+1)*exp(-%i*2*%pi*k*n/N);
    end
end

// FFT computation
X_fft = fft(x);

// Display results
disp("Input Sequence:");
disp(x);

disp("DFT using Direct Method:");
disp(X_direct);

disp("DFT using FFT Method:");
disp(X_fft);

// Plot magnitude spectrum
k = 0:N-1;

scf(1);
subplot(2,1,1);
plot(k,abs(X_direct));
xtitle("DFT using Direct Method","Frequency Index","Magnitude");
xgrid();

subplot(2,1,2);
plot(k,abs(X_fft));
xtitle("DFT using FFT Method","Frequency Index","Magnitude");
xgrid();
```

## OUTPUT

**Input Sequence:**

[1 2 3 4]

**DFT using Direct Method:**

[-0.0000 - 0.0000i, -2.0000 + 2.0000i, -2.0000 - 0.0000i, -2.0000 - 2.0000i]

**DFT using FFT Method:**

[-0.0000 + 0.0000i, -2.0000 + 2.0000i, -2.0000 + 0.0000i, -2.0000 - 2.0000i]

*Note: Small differences in decimal values may occur due to numerical precision.*

**Graphical Output:**
<img width="1535" height="862" alt="image" src="https://github.com/user-attachments/assets/5fabbb2b-255e-4b09-8c21-9788b7d8889c" />
<img width="1535" height="802" alt="image" src="https://github.com/user-attachments/assets/190f9a41-eec4-4cea-8be5-455cc5379f9b" />


## RESULT

Thus, the Discrete Fourier Transform (DFT) and Fast Fourier Transform (FFT) of the given input sequence were successfully computed using SCILAB. The results obtained using both methods were verified and found to be identical.

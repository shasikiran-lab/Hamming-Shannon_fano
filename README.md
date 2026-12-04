
clc;
clear;
close;

// Input sequence
x = [1 1 1 1 1 1 1 1];
N = length(x);

// Initialize
X = x;
M = N;

// DIF FFT Calculation
while M >= 2

    L = M / 2;

    for k = 0:M:N-1

        for n = 0:L-1

            a = X(k+n+1);
            b = X(k+n+L+1);

            W = exp(-%i * 2 * %pi * n / M);

            X(k+n+1) = a + b;
            X(k+n+L+1) = (a-b) * W;

        end
    end

    M = M / 2;

end

// Bit reversal
Y = zeros(1,N);
bits = log2(N);

for k = 0:N-1

    r = 0;
    temp = k;

    for j = 1:bits
        r = 2*r + modulo(temp,2);
        temp = floor(temp/2);
    end

    Y(r+1) = X(k+1);

end

// Display results
disp("Input Sequence:");
disp(x);

disp("DFT Output:");
disp(Y);

disp("Magnitude:");
disp(abs(Y));

disp("Phase:");
disp(angle(Y));

// Plot magnitude spectrum
scf(1);
plot2d3(0:N-1, abs(Y));

xtitle("Eight Point DFT using DIF FFT", ...
       "Frequency Index (k)", ...
       "Magnitude |X(k)|");

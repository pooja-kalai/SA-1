# SA-1

6.Write an assembly language program in 8086 to generate the Fibonacci series up to N terms and store the sequence in memory

# AIM:

To develop an 8086 Assembly Language program that generates the Fibanoacci series to N terms and store the sequence in memory.

# APPARATUS REQUIRED:


 8086 Microprocessor Emulator (e.g., EMU8086, DOSBox, or MASM/TASM assembler). PC or laptop with Windows/macOS/Linux. Text editor or IDE to write assembly code. Basic knowledge of 8086 instructions and registers.

 # ALGORITHM

Configure Timer 1 in Mode 1 (TMOD = 0x10) and set P1.0 as output. Load TH1:TL1 with the 10 ms preload (for 11.0592 MHz: TH1=0xDC, TL1=0x00). Clear TF1 and start Timer 1 by setting TR1. Wait until TF1 sets (timer overflow). Stop Timer 1 (clear TR1) and clear TF1. Toggle P1.0 (CPL P1.0). Repeat: reload TH1:TL1 and repeat the delay-wait-toggle sequence. Continue indefinitely to generate a 50 Hz square wave on P1.0.

# PROGRAM:

```.model small .stack 10h data segment cnt db 10 fib db 10 dup(0) data ends code segment assume cs: code, ds: data start: mov ax,data mov ds,ax mov al, 00h lea si,fib mov [si],al mov cl,cnt mov ch, 00h sub cx, 02h l: mov al, [si-1] add al, [si] laa inc si mov [si],al loop l mov ah, 4ch int 21h code ends end start```

# OUTPUT:
![WhatsApp Image 2025-10-28 at 10 18 31_ad463fe5](https://github.com/user-attachments/assets/2ebad210-0181-4c9c-91db-5889714cd241)

![WhatsApp Image 2025-10-28 at 10 18 01_4708cf11](https://github.com/user-attachments/assets/ddcd982d-2158-4090-8284-7195b8959e6e)

# RESULT
The program successfully generates the Fibanoacci series to N terms and store the sequence in memory , demonstrating correct use of loop and arithmetic instructions in the8086 microprocessor .

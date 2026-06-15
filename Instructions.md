## **call** : `call <target>` it does two things
	1. Pushes the address of the next instruction after the call instruction (the       return address) onto the stack 
	2. Jumps to target

## Sharedlibrary
Your assembly should look like
`.intel_syntax noprefix
`.global solve`
`solve:`
assemble a program with `as` and `ld`:
`as -o your-solve.o your-solve.s`
`ld -shared -o your-solve your-solve.o`
 `

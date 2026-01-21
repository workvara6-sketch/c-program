#include <stdio.h>
struct Animal {
    void (*makeSound)();   
};
void pigSound() {
    printf("Pig makes sound: Oink Oink\n");

void dogSound() {
    printf("Dog makes sound: Bow Bow\n");
}
int main() {
    struct Animal pig;
    struct Animal dog;
    pig.makeSound = pigSound;
    dog.makeSound = dogSound;
    printf("Animal Sounds:\n");
    pig.makeSound();
    dog.makeSound();
return 0;
}

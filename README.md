# Dheeksha-data-structure-07
#include <stdio.h>

int main(){
    int marks[5]={80,60,90,70,50};
    int i,j,temp;

    for(i=0;i<4;i++){
        for(j=0;j<4-i;j++){
            if(marks[j] > marks[j+1]){
                temp=marks[j];
                marks[j]=marks[j+1];
                marks[j+1]=temp;
            }
        }
    }

    printf("Sorted Marks:\n");
    for(i=0;i<5;i++)
        printf("%d ",marks[i]);

    return 0;
}
Sorted Marks:
50 60 70 80 90

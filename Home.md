Welcome to the First-year-C-coding-class wiki!
#include <stdio.h>

int main()
{
    char cname[20];
    float ic,tax;
    printf("enter the customer name and income");
    scanf("%s %f",cname,&ic);
    if(ic<150000)
    tax=ic*1;
    else if(ic>=150000 && ic<=300000)
    tax=ic*0.1;
    else if(ic>=300000 && ic<=500000)
    tax=ic*0.15;
    else
     tax=ic*0.20;
     ic=ic-tax;
     printf("customer name:%s\n income:%.2f\n********\ntax:%.2f",cname,ic,tax);
     
     
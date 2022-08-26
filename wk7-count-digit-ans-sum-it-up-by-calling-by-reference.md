there are 2 ways to pass parameters to a function : 

call by reference (change the variable of main func)  and call by value.

```
#include<iostream>
using namespace std;

int analyzeDigits(int num, int& outSum);

int main(){
    int num, countDigs,sumDigs;

    cout<<"Please enter a positive integer:"<<endl;
    cin>>num;

    countDigs= analyzeDigits(num, sumDigs);

    cout<<num<<" has "<<countDigs<<" digits and sum is "<<sumDigs;
    return 0;

}

int analyzeDigits(int num, int& outSum){
    int count, sum;
    int currDig;

    count=0;
    sum=0;
    while(num>0){
        currDig = num%10;
        count++;
        sum+=currDig;
        num=num/10;
    }
    
    outSum = sum;
    return count; 

}
```
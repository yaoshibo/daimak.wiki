

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define N 100
int main()
{
    char a[N],b[N];
    int i,m,j=0;
    scanf("%s",a);
    m=strlen(a);
    while(scanf("%s ",b)!=EOF)
    {
        int n=0;
        j++;
      int count=0;
      n=strlen(b);
       if(j>5)
    {printf("Out of limited!\n");}
    else{
      if(m!=n)
        printf("Wrong!\n");
      else{
        for(i=0;i<m;i++)
        {
            if(b[i]!=a[i])
                count++;
        }
        if(count!=0)
            {printf("Wrong!\n");}
        if(count==0)
        {printf("Welcome!\n");}
      }
    }
    }
}

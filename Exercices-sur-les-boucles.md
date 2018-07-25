
Déterminer ce qu'affiche chaque programme ci-dessous

## Boucle while

### 1
```javascript
var i=0;
while(i<5)
{
    console.log(i);
    i++;
}
```

### 2
```javascript
var i=0;
while(i<10)
{
    console.log(i);
    i=i+2;
}
```

### 3
```javascript
var i=5;
while(i<10)
{
    console.log(i);
    i++;
}
```

### 4
```javascript
var i=10;
while(i>0)
{
    console.log(i);
    i--;
}
```

### 5
```javascript
var maChaine = '';
var i=0;
while(i<5)
{
    maChaine = maChaine + ' ' + i;
    i++;
}
console.log(maChaine);
```

### 6
```javascript
var maChaine = '';
var i=0;
while(i<5)
{
    maChaine = i + ' ' + maChaine;
    i++;
}
console.log(maChaine);
```

### 7
```javascript
var maChaine = '';
var i=0;
while(i<10)
{
    maChaine = maChaine + ',' + i;
    i=i+2;
}
console.log(maChaine);
```

### 9
```javascript
var maChaine = '';
var i=10;
while(i>0)
{
    maChaine = maChaine + ',' + i;
    i--;
}
console.log(maChaine);
```

### 10
```javascript
var i=0;
while(i<5)
{
    console.log(i);
    console.log(i*i);
    i++;
}
```

### 11
```javascript
var i=0;
while(i<4)
{
    console.log(i);
    console.log(i*2);
}
```

### 12
```javascript
var monBooleen = true;
var i=0;
while(i<5)
{
    if(monBooleen)
    {
        console.log("Coucou !");
    }
    i++;
}
```

### 12.a
```javascript
var monBooleen = true;
var i=0;
while(i<5)
{
    console.log(monBooleen);
    monBooleen = !monBooleen;
    i++;
}
```

### 13
```javascript
var monBooleen = true;
var i=0;
while(i<5)
{
    if(monBooleen)
    {
        console.log("Coucou !");
    }
    else
    {
        console.log("Salut !");
    }
    monBooleen = !monBooleen;
    i++;
}
```

### 14
```javascript
var i=10;
while(i>0)
{
    i--;
    console.log('i');    
    i--;
}
```

## Boucle for

### 1
```javascript
for(var i=0;i<6;i++;)
{
    console.log(i);
}
```

### 2
```javascript
for(var i=0;i<15;i=i+3)
{
    console.log(i);
}
```

### 3
```javascript
for(var i=10;i<15;i++)
{
    console.log(i);
}
```

### 4
```javascript
for(var i=8;i>0;i--)
{
    console.log(i);
}
```

### 5
```javascript
var maChaine = '';

for(var i=0;i<4;i++)
{
    maChaine = maChaine + ',' + i;
}
console.log(maChaine);
```

### 6
```javascript
var maChaine = '';

for(var i=0;i<6;i++)
{
    maChaine = i + ':' + maChaine;
}
console.log(maChaine);
```

### 7
```javascript
var maChaine = '';

for(var i=0;i<8;i=i+2;)
{
    maChaine = maChaine + ' ';
    maChaine = maChaine + i;
}
console.log(maChaine);
```

### 8
```javascript
var maChaine = '';

for(var i=10;i>0;i--)
{
    maChaine = maChaine + ' ';
    maChaine = maChaine + i;
}
console.log(maChaine);
```

### 9
```javascript
for(var i=0;i<6;i++)
{
    console.log(i);
    console.log(i*i);
}
```

### 10
```javascript
var i=0;
for(var i=0;i<6;i+1)
{
    console.log(i);
    console.log(i*2);
}
```

### 11
```javascript
var monBooleen = true;

for(var i=0;i<5;i++)
{
    if(!monBooleen)
    {
        console.log("Hello!");
    }    
}
```

### 12
```javascript
var monBooleen = true;

for(var i=0;i<5;i++)
{
    console.log(monBooleen);
    monBooleen = !monBooleen;    
}
```

### 13
```javascript
var monBooleen = true;

for(var i=0;i<5;i++)
{
    if(monBooleen)
    {
        console.log("Hello !");
    }
    else
    {
        console.log("Hi !");
    }
    monBooleen = !monBooleen;    
}
```

### 14
```javascript
for(var i=10;i>0;i--)
{   
    console.log('i');    
}
```

### 15
```javascript
for(var i=0;i<7;i++)
{   
    console.log(i);    
    i++;
}
```

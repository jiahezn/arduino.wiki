Welcome to the arduino wiki!
int p;
//char terminator = ',';
void setup()
{
Serial.begin(9600);
pinMode(13,OUTPUT);
}
void loop()
{
  while(Serial.available()>0){  
      delay(100);  
       p=Serial.parseInt(); 
   if(Serial.read()=='X')
  {
    switch(p){
    case 10122:
  digitalWrite(13, HIGH);
 //comdata=0;
  delay(300);
  digitalWrite(13, LOW);
  delay(300);
    break;}
  }
   Serial.print("CN10111X");//收到‘a'后向主机发一个’b'
  } 
}                      
}
主机---------从机
int p;
//char target[] ="test";
int i=10;
void setup()
{
Serial.begin(9600); //设置串口速度
 while(Serial.read()>= 0){} //clear serialbuffer 
pinMode(13,OUTPUT);//一般13口上都有一个已经接好的LED，所以用这个口子，少接些元件
}
void loop()
{
 if(i>0)//启动时的开关信号，这样可以避免主程序陷入死循环
  {Serial.print("10122X");//先向从机发一个‘a’，
    i=0;}
 while(Serial.available()>0){  
      delay(100);  
       p=Serial.parseInt();  
    // Serial.print("Serial.readStringUntil: ");  
      //Serial.println(comdata);  
    
 if(Serial.read()=='X'){
   // case bad102:
   switch(p){
    case 10111:
  digitalWrite(13, HIGH);
  delay(300);
  digitalWrite(13, LOW);
  delay(300);
  break;}
  //default://让13脚的LED闪烁}
  //comdata=0;
  i=10;//让i重新赋值
    }
 }
} 
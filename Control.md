主函数：
int main(void){
    RCCInitialize();                
    CPGInitialize();
    Timer2Initialize();             
    Timer3Initialize(500);          
    UARTInitialize();               
    NVICInitialize();               
    GPIOInitialize();
    GPIO_SetBits(GPIOC,GPIO_Pin_13);
    GPIO_WriteBit(GPIOB,GPIO_Pin_6,0);
    GPIO_WriteBit(GPIOB,GPIO_Pin_5,0);
    //GPIO_SetBits(GPIOB,GPIO_Pin_5|GPIO_Pin_6);
    while(1);
}
***


void RCCInitialize(void){
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA | RCC_APB2Periph_GPIOB | RCC_APB2Periph_GPIOC | RCC_APB2Periph_AFIO, ENABLE);
}
   RCC的初始化
***


void CPGInitialize(void){
    Reg.Speed=0;
    Reg.Direct=7;
    Reg.Mode=0;
    Reg.ServoOffset[0] = 0;
    Reg.ServoOffset[1] = 0;
    Reg.ServoOffset[2] = 0;
    ReadParameter();
}
  速度方向，模式，发动机的初始化
***

void ReadParameter(void)
{
	Config ConfigRead;
	
	FlashReadWords(ConfigAddress,(u32 *)&ConfigRead,4);
	if(ConfigRead.Version == VERSION){
		Reg.ServoOffset[0] = ConfigRead.ServoOffset[0];
		Reg.ServoOffset[1] = ConfigRead.ServoOffset[1];
		Reg.ServoOffset[2] = ConfigRead.ServoOffset[2];
	}else{
		Reg.ServoOffset[0] = 0;
		Reg.ServoOffset[1] = 0;
		Reg.ServoOffset[2] = 0;
		SaveParameter();
	}
}
  紧接着上面，对发动机进行配置，其参数的写入。
***


void SaveParameter(void)
{
	Config ConfigSave;
	if(isFlashBusy)return;
	ConfigSave.ServoOffset[0] = Reg.ServoOffset[0];
	ConfigSave.ServoOffset[1] = Reg.ServoOffset[1];
	ConfigSave.ServoOffset[2] = Reg.ServoOffset[2];
	ConfigSave.Version = VERSION;
	FlashWriteWords(ConfigAddress,(u32 *)&ConfigSave,4);
	/*
	PID *PIDRead;
	PIDSave=&Roll;
	//FlashWriteBytes(0x08008000,(u8 *)&PIDSave,4);
	FlashWriteWords(0x08008000,(u32 *)PIDSave,7);
	
	PIDRead=&Pitch;
	//FlashReadBytes(0x08008000,(u8 *)&PIDRead,4);
	FlashReadWords(0x08008000,(u32 *)PIDRead,7);
	PIDRead++;*/
}
  发动机参数的储存寄存器；以及读取地址，字节
***


void Timer2Initialize(void)
{
	TIM_TimeBaseInitTypeDef	TIM_TimeBaseStructure;
	TIM_OCInitTypeDef		TIM_OCInitStructure;
	GPIO_InitTypeDef        GPIO_InitStructure;
    
	  关闭Jtag
	  ／／GPIO_PinRemapConfig(GPIO_Remap_SWJ_Disable,ENABLE);
	GPIO_PinRemapConfig(GPIO_Remap_SWJ_JTAGDisable,ENABLE);
	
	   四路PWM GPIO 端口重映射
	GPIO_PinRemapConfig(GPIO_FullRemap_TIM2,ENABLE);
	
	 //PWM GPIO设定
	 //GPIO_InitStructure.GPIO_Pin=GPIO_Pin_0|GPIO_Pin_1|GPIO_Pin_2;//|GPIO_Pin_3; //四路PWM输出
	 //GPIO_InitStructure.GPIO_Mode=GPIO_Mode_AF_PP;
	 //GPIO_InitStructure.GPIO_Speed=GPIO_Speed_10MHz;
	 //GPIO_Init(GPIOA, &GPIO_InitStructure);
	GPIO_InitStructure.GPIO_Pin=GPIO_Pin_3|GPIO_Pin_10|GPIO_Pin_11;		//四路PWM输出
	GPIO_InitStructure.GPIO_Mode=GPIO_Mode_AF_PP;
	GPIO_InitStructure.GPIO_Speed=GPIO_Speed_10MHz;
	GPIO_Init(GPIOB, &GPIO_InitStructure);
	
	GPIO_InitStructure.GPIO_Pin=GPIO_Pin_15;				//四路PWM输出
	GPIO_InitStructure.GPIO_Mode=GPIO_Mode_AF_PP;
	GPIO_InitStructure.GPIO_Speed=GPIO_Speed_10MHz;
	GPIO_Init(GPIOA, &GPIO_InitStructure);
	
	
	 //APB定时器2允许
	RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);
	 //频率设定
	TIM_TimeBaseStructure.TIM_Period = 40000;				//计数上线		20ms
	TIM_TimeBaseStructure.TIM_Prescaler = 36-1;				//pwm时钟分频	2MHZ
	TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;						
	TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;		//向上计数
	TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);
	
	/* PWM1 Mode configuration: Channel */
	TIM_OCInitStructure.TIM_OCMode = TIM_OCMode_PWM1;
	TIM_OCInitStructure.TIM_OutputState = TIM_OutputState_Enable;
	TIM_OCInitStructure.TIM_Pulse = 3000;					//初始占空比
	TIM_OCInitStructure.TIM_OCPolarity = TIM_OCPolarity_High;
	//CH1
	TIM_OC1Init(TIM2, &TIM_OCInitStructure);
	TIM_OC1PreloadConfig(TIM2, TIM_OCPreload_Enable);
	//CH2
	TIM_OC2Init(TIM2, &TIM_OCInitStructure);
	TIM_OC2PreloadConfig(TIM2, TIM_OCPreload_Enable);
	//CH3
	TIM_OC3Init(TIM2, &TIM_OCInitStructure);
	TIM_OC3PreloadConfig(TIM2, TIM_OCPreload_Enable);
	//CH4
	TIM_OC4Init(TIM2, &TIM_OCInitStructure);
	TIM_OC4PreloadConfig(TIM2, TIM_OCPreload_Enable);
	//ARR
	TIM_ARRPreloadConfig(TIM2, ENABLE);
	TIM_ClearFlag(TIM2,TIM_FLAG_Update);
	TIM_ITConfig(TIM2,TIM_IT_Update,ENABLE);
	//开启定时器
	TIM_Cmd(TIM2, ENABLE);
    TIM2->CCR1=3000;
    TIM2->CCR1=3000;
    TIM2->CCR1=3000;
    TIM2->CCR1=3000;
}
    定时器2的相关设置 初始化PWM产生
***


void Timer3Initialize(u16 us)
{
	TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;	//基础设置，时基和比较输出设置，由于这里只需定时，所以不用OC比较输出
	RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM3,ENABLE);
	TIM_DeInit(TIM3);
	TIM_TimeBaseStructure.TIM_Period=us;		//装载值
	TIM_TimeBaseStructure.TIM_Prescaler=72-1;
	TIM_TimeBaseStructure.TIM_ClockDivision=TIM_CKD_DIV1;
	TIM_TimeBaseStructure.TIM_CounterMode=TIM_CounterMode_Up;
	TIM_TimeBaseInit(TIM3,&TIM_TimeBaseStructure);
	TIM_ClearFlag(TIM3,TIM_FLAG_Update);
	TIM_ITConfig(TIM3,TIM_IT_Update,ENABLE);
	TIM_Cmd(TIM3,ENABLE);
}
  定时器3 500us定时器中断（Timer3Initialize(500);）
***


void UARTInitialize(void)
{
	USART_InitTypeDef USART_InitStructure;               			//串口设置默认参数声明
	GPIO_InitTypeDef GPIO_InitStructure;					//GPIO设置默认参数声明
	RCC_APB2PeriphClockCmd(RCC_APB2Periph_USART1 , ENABLE);			//RCC时钟设置，串口1时钟开启
	USART1Data.fTX = 1;							//串口数据参数初始化
    USART1Data.TXCount = 0;
    USART1Data.TXLength = 0;
    USART1Data.TXData = (u8 *)malloc(sizeof(u8)*(TXBufferLength));              //申请发送数据空间
    USART1Data.RXCount = 0;
    USART1Data.RXLength = 0;
    USART1Data.RXData = (u8 *)malloc(sizeof(u8)*(RXBufferLength));              //申请响应长度的数据空间
	
    USART_InitStructure.USART_BaudRate = 115200;                                //波特率115200 
	USART_InitStructure.USART_WordLength = USART_WordLength_8b; 	        //字长8位 
    USART_InitStructure.USART_StopBits = USART_StopBits_1;			//1位停止字节 
    USART_InitStructure.USART_Parity = USART_Parity_No;				//无奇偶校验 
    USART_InitStructure.USART_HardwareFlowControl = USART_HardwareFlowControl_None;	//无流控制
    USART_InitStructure.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;			//打开Rx接收和Tx发送功能 
	USART_Init(USART1, &USART_InitStructure);					//串口参数初始化
    USART_ClearITPendingBit(USART1, USART_IT_TC);
    USART_ClearITPendingBit(USART1, USART_IT_RXNE);
	USART_ITConfig(USART1, USART_IT_TC, ENABLE);					//串口中断开启
    USART_ITConfig(USART1, USART_IT_RXNE, ENABLE);
    USART_Cmd(USART1, ENABLE);
    
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_9;                                           //PA9 TX1
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_OD;					//默认OD门复用输出，需上拉
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_10MHz;				//GPIO速度10MHz
	GPIO_Init(GPIOA, &GPIO_InitStructure);                                          //TX初始化 
    
	GPIO_InitStructure.GPIO_Pin = GPIO_Pin_10;                     	                //PA10 RX1
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IN_FLOATING; 			        //浮空输入
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_10MHz;				//GPIO速度10MHz
	GPIO_Init(GPIOA, &GPIO_InitStructure);                                          //RX初始化 	
}
  串口初始化处理
***


void NVICInitialize(void)
{
       （//	GPIO_InitTypeDef GPIO_InitStructure;
	NVIC_InitTypeDef NVIC_InitStructure;
	NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);
	
        //定时器2中断）
	NVIC_InitStructure.NVIC_IRQChannel=TIM2_IRQn;					//定时器中断2
	NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority=2;			        //中断抢占优先级1	
	NVIC_InitStructure.NVIC_IRQChannelSubPriority=2;				//中断响应优先级2
	NVIC_InitStructure.NVIC_IRQChannelCmd=ENABLE;					//使能中断
	NVIC_Init(&NVIC_InitStructure);	
	
        //定时器3中断
	NVIC_InitStructure.NVIC_IRQChannel=TIM3_IRQn;					//定时器中断3
	NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority=3;			        //中断抢占优先3
	NVIC_InitStructure.NVIC_IRQChannelSubPriority=3;				//中断响应优先级2
	NVIC_InitStructure.NVIC_IRQChannelCmd=ENABLE;					//使能中断
	NVIC_Init(&NVIC_InitStructure);								        //初始化
	
	NVIC_InitStructure.NVIC_IRQChannel = USART1_IRQn;				//通道设置为串口1中断 
	NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1; 		        //中断抢占优先级1
	NVIC_InitStructure.NVIC_IRQChannelSubPriority = 1;				//中断响应优先级2
	NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;					//打开中断 
	NVIC_Init(&NVIC_InitStructure);									//初始化 
    
    NVIC_InitStructure.NVIC_IRQChannel = USART2_IRQn;				         //通道设置为串口1中断 
	NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1; 		         //中断抢占优先级1
	NVIC_InitStructure.NVIC_IRQChannelSubPriority = 2;				 //中断响应优先级2
	NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;					 //打开中断 
	NVIC_Init(&NVIC_InitStructure);							 		//初始化 
	
    （//	NVIC_InitStructure.NVIC_IRQChannel = EXTI0_IRQn;				//通道设置为串口1中断 
   //	NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 0; 		        //中断抢占优先级1
   //	NVIC_InitStructure.NVIC_IRQChannelSubPriority = 0;				//中断响应优先级2
   //	NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;					//打开中断 
   //	NVIC_Init(&NVIC_InitStructure);									//初始化） 	
}
  中断初始化处理
***


void GPIOInitialize(void)
{
	GPIO_InitTypeDef GPIO_InitStructure;						//LED
	GPIO_InitStructure.GPIO_Pin=GPIO_Pin_13;					
	GPIO_InitStructure.GPIO_Mode=GPIO_Mode_Out_PP;
	GPIO_InitStructure.GPIO_Speed=GPIO_Speed_10MHz;
	GPIO_Init(GPIOC, &GPIO_InitStructure);
    （//GPIO_PinRemapConfig(GPIO_Remap_SWJ_NoJTRST,ENABLE);）
    GPIO_InitStructure.GPIO_Pin=GPIO_Pin_5|GPIO_Pin_6;					
	GPIO_InitStructure.GPIO_Mode=GPIO_Mode_Out_PP;
	GPIO_InitStructure.GPIO_Speed=GPIO_Speed_10MHz;
	GPIO_Init(GPIOB, &GPIO_InitStructure);		
}
  总线扩展器，即通用输入输出的初始化设置
***

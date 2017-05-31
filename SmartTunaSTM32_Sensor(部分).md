# MPU&I2C
MPU6050 对陀螺仪和加速度计分别用了三个16 位的ADC，将其测量的模拟量转化为可输出的数字量。为了精确跟踪快速和慢速的运动，传感器的测量范围都是用户可控的，陀螺仪可测范围为±250，±500，±1000，±2000°/秒（dps），加速度计可测范围为±2，±4，±8，±16g。

MPU6050其实就是一个 I2C 器件，里面有很多寄存器（但是我们用到的只有几个），我们通过读写寄存器来操作这个芯片。所以首要问题就是 STM32 和 MPU6050 的 I2C通信。

**配置 STM32**

1）时钟 RCC 

2）GPIO 配置

3）I2C 配置


    void IICInitialize(void)
    {
	    GPIO_InitTypeDef GPIO_InitStructure;
	    I2C_InitTypeDef I2C_InitStructure;
 	    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);
	    RCC_APB1PeriphClockCmd(RCC_APB1Periph_I2C1, ENABLE);
	    /* Configure IO connected to IIC*********************/
	    GPIO_InitStructure.GPIO_Pin =  GPIO_Pin_6 | GPIO_Pin_7;
	    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_2MHz;
	    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_OD;
	    GPIO_Init(GPIOB, &GPIO_InitStructure);

	    I2C_InitStructure.I2C_Mode = I2C_Mode_I2C;
	    I2C_InitStructure.I2C_DutyCycle = I2C_DutyCycle_2;
	    I2C_InitStructure.I2C_OwnAddress1 =0x09;
	    I2C_InitStructure.I2C_Ack = I2C_Ack_Enable;
	    I2C_InitStructure.I2C_AcknowledgedAddress = I2C_AcknowledgedAddress_7bit;
	    I2C_InitStructure.I2C_ClockSpeed = 200000;

	    I2C_Cmd(I2C1, ENABLE);   

	    I2C_Init(I2C1, &I2C_InitStructure);
    }

(from"IIC.c")

**初始化 MPU6050**

    void MPUInitialize(void)
    {
	    Delay_ms(200);
	    MPU6050_setSleepEnabled(0);  //唤醒
    	    Delay_ms(200);
	    MPU6050_setClockSource(MPU6050_CLOCK_PLL_XGYRO);   //设置时钟源
	    Delay_ms(50);
	    MPU6050_setFullScaleGyroRange(MPU6050_GYRO_FS_2000); //设置角加速度量程2000°/秒
	    Delay_ms(50);
	    MPU6050_setFullScaleAccelRange(MPU6050_ACCEL_FS_4); // 设置加速度量程为4g
	    Delay_ms(50);
	    MPU6050_setDLPF(MPU6050_DLPF_BW_42); // 设置采样频率
	    Delay_ms(50);
	    MPU6050_setI2CMasterModeEnabled(0);
	    Delay_ms(50);
	    MPU6050_setI2CBypassEnabled(1);
	    Delay_ms(50);
	    AccelOffset.Z=-1500;
    }

（from"MPU.c"）

**I2C 核心程序 （读/写）**

1）写入寄存器

一次写操作分为几个步骤： 

发送开始信号 -> 起始成功? -> 发送 MPU6050 地址、状态（写）-> 写地址成功? 

-> 发送 MPU6050内部某个待写寄存器地址 -> 发送成功? -> 发送要写入的内容 

-> 发送成功？ -> 发送结束信号

    void IICWriteByte(unsigned char id,unsigned char write_address,unsigned char byte)
    {
	    I2C_GenerateSTART(I2C1,ENABLE);
	    //产生起始条件
	    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT));
	    //等待ACK(正确应答)
	    I2C_Send7bitAddress(I2C1,id,I2C_Direction_Transmitter);
	    //向设备发送设备地址
	    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED));
	    //等待ACK
	    I2C_SendData(I2C1, write_address);
	    //寄存器地址
	    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED));
	    //等待ACK
	    I2C_SendData(I2C1, byte);
	    //发送数据
	    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED));
	    //发送完成
	    I2C_GenerateSTOP(I2C1, ENABLE);
	    //产生结束信号
    }

(from"IIC.c")

2）读寄存器
因为加速度值和角速度值都在寄存器里，所以必须读它才能获得数据。

    unsigned char IICReadByte(unsigned char  id, unsigned char read_address)
    {  
	    unsigned char temp; 	
	    while(I2C_GetFlagStatus(I2C1, I2C_FLAG_BUSY));
	    //等待I2C
	    I2C_GenerateSTART(I2C1, ENABLE);
	    //产生起始信号
	    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT));
	    //EV5
	    I2C_Send7bitAddress(I2C1, id, I2C_Direction_Transmitter);
	    //发送地址
	    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED));
	    //EV6
	    I2C_Cmd(I2C1, ENABLE);
	    //重新设置可以清除EV6
	    I2C_SendData(I2C1, read_address);  
	    //发送读的地址
	    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED));
	    //EV8 
	    I2C_GenerateSTART(I2C1, ENABLE);
	    //重新发送
	    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT));
	    //EV5
	    I2C_Send7bitAddress(I2C1, id, I2C_Direction_Receiver);
	    //发送读地址
	    while(!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_RECEIVER_MODE_SELECTED));
	    //EV6  
	    I2C_AcknowledgeConfig(I2C1, DISABLE);
	    I2C_GenerateSTOP(I2C1, ENABLE);
	    //关闭应答和停止条件产生
	    while(!(I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_RECEIVED)));     
	    temp = I2C_ReceiveData(I2C1);
	    I2C_AcknowledgeConfig(I2C1, ENABLE);
	    return temp;
    }

(from"IIC.c")

调用读写byte的函数再构造出具体读写data的函数IICReadData、IICwriteBits

MPU中数据存入结构中

    void MPUCalculateData(void)
    {
	    MPUReadData();    
	    //读取MPU6050的加速度数据
	    Accel.X	=((((int16_t)MPUData[0]) << 8) | MPUData[1])  - AccelOffset.X;
	    Accel.Y	=((((int16_t)MPUData[2]) << 8) | MPUData[3]) - AccelOffset.Y;
	    Accel.Z	=((((int16_t)MPUData[4]) << 8) | MPUData[5]) - AccelOffset.Z;
	    Reg.MPUX = Accel.X;
	    Reg.MPUY = Accel.Y;
	    Reg.MPUZ = Accel.Z;
	    
	    //读取MPU6050的角加速度数据
	    Gyro.X	=((((int16_t)MPUData[8]) << 8) | MPUData[9]) - GyroOffset.X;
	    Gyro.Y	=((((int16_t)MPUData[10]) << 8) | MPUData[11]) - GyroOffset.Y;
            Gyro.Z	=((((int16_t)MPUData[12]) << 8) | MPUData[13]) - GyroOffset.Z;
    }

（from"MPU.c"）

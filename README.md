

// 3.a 
#define MCP4132_SPI_FREQ_HZ  (1000000)  

static spi_device_handle_t mcp4132_handle;

void spi_bus_init(void)
{
    
    spi_bus_config_t bus_cfg = {
        .mosi_io_num   = MCP4132_PIN_MOSI,
        .miso_io_num   = MCP4132_PIN_MISO,
        .sclk_io_num   = MCP4132_PIN_CLK,
        .quadwp_io_num = -1,   
        .quadhd_io_num = -1,   
    };

    spi_bus_initialize(SPI2_HOST, &bus_cfg, SPI_DMA_CH_AUTO);

    
    spi_device_interface_config_t dev_cfg = {
        .clock_speed_hz = MCP4132_SPI_FREQ_HZ,
        .mode           = 0,
        .spics_io_num   = MCP4132_PIN_CS,
        .queue_size     = 1,
    };

    spi_bus_add_device(SPI2_HOST, &dev_cfg, &mcp4132_handle);
}


//3.b

esp_err_t mcp4132_write_register(uint8_t address, uint16_t value)
{
    uint8_t buf[2];

    
    buf[0] = ((address & 0x0F) << 4) | ((value >> 8) & 0x01);

    
    buf[1] = (uint8_t)(value & 0xFF);

    spi_transaction_t t = {
        .length    = 16,
        .tx_buffer = buf,
        .rx_buffer = NULL,
    };

    return spi_device_transmit(mcp4132_handle, &t);
}


//3.c
 int16_t mcp4132_read_register(uint8_t address)
{
    uint8_t tx_buf[2];
    uint8_t rx_buf[2];

    
    tx_buf[0] = ((address & 0x0F) << 4) | (0x03 << 2);
    tx_buf[1] = 0x00;   

    spi_transaction_t t = {
        .length    = 16,
        .tx_buffer = tx_buf,
        .rx_buffer = rx_buf,
    };

    esp_err_t err = spi_device_transmit(mcp4132_handle, &t);

    if (err != ESP_OK) {
        return -1;
    }

   
    uint16_t d8   = (uint16_t)(rx_buf[0] & 0x01) << 8;
    uint16_t d7d0 = (uint16_t)(rx_buf[1]);

    return (int16_t)(d8 | d7d0);
}

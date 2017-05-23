# Week 1
## 5/23/2017
Using the [Game Boy Hardware Documentation](http://marc.rawer.de/Gameboy/Docs/GBCPUman.pdf), I set up the initial classes for the Game Boy's memory. Initially everything was done in one monolithic Memory class, with each segment (Cartridge ROM, Video RAM, Switchable RAM, etc.) contained within its own byte array:
```
uint8_t Cartridge[0x8000]; // 0x0000 - 0x8000
uint8_t VideoRAM[0x2000]; // 0x8000 - 0x9FFF
uint8_t SwitchableRAM[0x2000]; // 0xA000 - 0xBFFF
uint8_t WorkingRAM[0x2000]; // 0xC000 - 0xDFFF
uint8_t WorkingRAMShadow[0x1E00]; // 0xE000 - 0xFDFF
uint8_t Graphics[0xA0]; // 0xFE00 - 0xFE9F
uint8_t Unusable[0x60]; // 0xFEA0 - 0xFEFF
uint8_t IO[0x80]; // 0xFF00 - 0xFF7F
uint8_t ZeroPageRAM[0x80]; // 0xFF80 - 0xFFFF
```
To enable easier access to specific bytes within the memory, I added an indexing operator, which would get the byte from the correct memory segment:
```
uint8_t& operator[](uint16_t address)
{
	if (address < 0x8000)
	{
		return Cartridge[address];
	}
	else if (address < 0xA000)
	{
		return VideoRAM[address - 0x8000];
	}
	else if (address < 0xC000)
	{
		return SwitchableRAM[address - 0xA000];
	}
	else if (address < 0xE000)
	{
		return WorkingRAM[address - 0xC000];
	}
	else if (address < 0xFE00)
	{
		return WorkingRAM[address - 0xE000];
	}
	else if (address < 0xFEA0)
	{
		return Graphics[address - 0xFE00];
	}
	else if (address < 0xFF00)
	{
		throw std::exception("Unusable memory!");
	}
	else if (address < 0xFF80)
	{
		return IO[address - 0xFEA0];
	}
	else if (address < 0x10000)
	{
		return ZeroPageRAM[address - 0xFF80];
	}
	else
	{
		throw std::exception("address out of range!");
	}
}
```
While this works for individual bytes, some instructions require words. In addition, the syntax could likely get confusing, so I also added Read and Write functions for both bytes and words (words will do bit-shifting of byte reads/writes):
```
uint8_t Memory::ReadByte(uint16_t address) const
{
	return (*this)[address];
}
uint16_t Memory::ReadWord(uint16_t address) const
{
	return ((*this)[address + 1] << 8) | (*this)[address];
}
void Memory::WriteByte(uint16_t address, uint8_t value)
{
	(*this)[address] = value;
}
void Memory::WriteWord(uint16_t address, uint16_t value)
{
	(*this)[address] = value & 0x00FF;
	(*this)[address + 1] = (value & 0xFF00) >> 8;
}
```

With all that done, I realized I could extract the Cartridge into its own class. In the future I might do that with additional segments (in particular the graphics-related segments).

In addition, I set up the primary registers using unions as described in [CTurt's article about his Game Boy emulator](http://cturt.github.io/cinoop.html).
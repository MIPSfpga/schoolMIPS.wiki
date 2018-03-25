
TARGET_FILE = cpu_diagram.gif

all: \
	copy \
	gif \
	clean

gif:
	convert -delay 20 -loop 0 temp/*.jpg $(TARGET_FILE)

copy:
	mkdir -p temp
	cp 00_simple.jpg temp/00_simple_1.jpg
	cp 00_simple.jpg temp/00_simple_2.jpg
	cp 00_simple.jpg temp/00_simple_3.jpg
	cp 00_simple.jpg temp/00_simple_4.jpg
	cp 00_simple.jpg temp/00_simple_5.jpg

	cp 00_simple.jpg temp/00_simple_1.jpg
	cp 00_simple.jpg temp/00_simple_2.jpg
	cp 00_simple.jpg temp/00_simple_3.jpg
	cp 00_simple.jpg temp/00_simple_4.jpg
	cp 00_simple.jpg temp/00_simple_5.jpg

	cp 01_mem.jpg temp/01_mem_1.jpg
	cp 01_mem.jpg temp/01_mem_2.jpg
	cp 01_mem.jpg temp/01_mem_3.jpg
	cp 01_mem.jpg temp/01_mem_4.jpg
	cp 01_mem.jpg temp/01_mem_5.jpg

	cp 02_irq.jpg temp/02_irq_1.jpg
	cp 02_irq.jpg temp/02_irq_2.jpg
	cp 02_irq.jpg temp/02_irq_3.jpg
	cp 02_irq.jpg temp/02_irq_4.jpg
	cp 02_irq.jpg temp/02_irq_5.jpg

	cp 03_pipeline.jpg temp/03_pipeline_1.jpg
	cp 03_pipeline.jpg temp/03_pipeline_2.jpg
	cp 03_pipeline.jpg temp/03_pipeline_3.jpg
	cp 03_pipeline.jpg temp/03_pipeline_4.jpg
	cp 03_pipeline.jpg temp/03_pipeline_5.jpg

	cp 04_pipeline_irq.jpg temp/04_pipeline_irq_1.jpg
	cp 04_pipeline_irq.jpg temp/04_pipeline_irq_2.jpg
	cp 04_pipeline_irq.jpg temp/04_pipeline_irq_3.jpg
	cp 04_pipeline_irq.jpg temp/04_pipeline_irq_4.jpg
	cp 04_pipeline_irq.jpg temp/04_pipeline_irq_5.jpg

	cp 05_pipeline_ahb.jpg temp/05_pipeline_ahb_1.jpg
	cp 05_pipeline_ahb.jpg temp/05_pipeline_ahb_2.jpg
	cp 05_pipeline_ahb.jpg temp/05_pipeline_ahb_3.jpg
	cp 05_pipeline_ahb.jpg temp/05_pipeline_ahb_4.jpg
	cp 05_pipeline_ahb.jpg temp/05_pipeline_ahb_5.jpg

clean:
	rm -rf temp

perform size(640, 360) or size(640, 260, P2D),  set N to 2, the sketch show different figure, N=1 too, but show same figure at N>=3. 

float[] x = {50, 320, 600};
float[] y = {50, 250, 180};
int N=3; 

void setup() {
  size(640, 360);
  //size(640,360, P2D);
  noFill();
}

void draw() {
  beginShape();
  for (int i=0; i<N; i++) vertex(x[i], y[i]);
  endShape();
}
# Shaders WebGL 1 (source exacte)

Extraits mécaniquement d'`index.html`. Toute modification d'un shader se reporte ici. Usage et uniforms : [rendu-3d.md](rendu-3d.md).

## Particules — vertex (`VS`)
```glsl
attribute vec3 aPosition;
attribute vec3 aColor;
attribute float aSize;
uniform mat4 uProj;
uniform mat4 uView;
uniform float uPixelRatio;
uniform float uMaxPointSize;
uniform float uShadowR;
varying vec3 vColor;
varying float vFade;
void main(){
  vec4 viewPos = uView * vec4(aPosition, 1.0);
  gl_Position = uProj * viewPos;
  float dist = max(-viewPos.z, 0.05);
  float distEff = 1.515 * pow(dist, 0.8);
  float sizePx = (aSize * 13.0 / distEff) * uPixelRatio;
  gl_PointSize = clamp(sizePx, 1.25, uMaxPointSize);
  vColor = aColor;
  vFade = max(clamp(sizePx / 2.2, 0.0, 1.0), 0.55);
  if(uShadowR > 0.0){
    vec3 bhV = (uView * vec4(0.0, 0.0, 0.0, 1.0)).xyz;
    float dBH = length(bhV);
    float dP = length(viewPos.xyz);
    if(dP > dBH){
      vec3 rdir = viewPos.xyz / max(dP, 0.001);
      float along = dot(rdir, bhV);
      float b = length(bhV - rdir*along);
      vFade *= smoothstep(uShadowR*0.8, uShadowR*1.15, b);
    }
  }
}
```

## Particules — fragment (`FS`)
```glsl
precision mediump float;
uniform float uBoost;
varying vec3 vColor;
varying float vFade;
void main(){
  vec2 uv = gl_PointCoord * 2.0 - 1.0;
  float d = dot(uv, uv);
  if(d > 1.0) discard;
  float glow = exp(-d * 3.6);
  gl_FragColor = vec4(vColor * glow * uBoost, glow * 0.92 * vFade);
}
```

## Vue artistique — vertex (`CINE_VS`)
```glsl
attribute vec2 aQuad; void main(){ gl_Position = vec4(aQuad, 0.0, 1.0); }
```

## Vue artistique — fragment (`CINE_FS`)
```glsl
#ifdef GL_FRAGMENT_PRECISION_HIGH
precision highp float;
#else
precision mediump float;
#endif
uniform vec2 uRes;
uniform float uTime;
uniform vec3 uCamPos;
uniform vec3 uCamFwd;
uniform vec3 uCamRight;
uniform vec3 uCamUp;

float hash21(vec2 p){ p = fract(p*vec2(123.34, 456.21)); p += dot(p, p+45.32); return fract(p.x*p.y); }

vec3 stars(vec3 rd){
  vec2 sph = vec2(atan(rd.z, rd.x), asin(clamp(rd.y, -1.0, 1.0)));
  vec2 grid = sph * vec2(60.0, 34.0);
  vec2 id = floor(grid);
  vec2 gv = fract(grid) - 0.5;
  float h = hash21(id);
  vec3 col = vec3(0.0);
  if(h > 0.90){
    vec2 offs = vec2(hash21(id+13.1), hash21(id+7.7)) - 0.5;
    float d = length(gv - offs*0.8);
    float b = (h-0.90)/0.10;
    float tint = hash21(id+3.3);
    vec3 sc = mix(vec3(0.85,0.9,1.0), vec3(1.0,0.9,0.75), tint);
    col += sc * b * smoothstep(0.09, 0.0, d);
  }
  return col;
}

void main(){
  vec2 uv = (gl_FragCoord.xy*2.0 - uRes) / uRes.y;
  vec3 rd = normalize(uCamFwd*2.1 + uCamRight*uv.x + uCamUp*uv.y);
  vec3 p = uCamPos;
  vec3 hv = cross(p, rd);
  float h2 = dot(hv, hv);
  vec3 col = vec3(0.0);
  float trans = 1.0;
  float minR2 = 1e9;
  bool captured = false;
  for(int i=0;i<210;i++){
    float r2 = dot(p, p);
    minR2 = min(minR2, r2);
    if(r2 < 1.0){ captured = true; break; }
    if(r2 > 4000.0) break;
    float r = sqrt(r2);
    float dt = clamp(r*0.11, 0.045, 0.85);
    rd += (-1.5 * h2 / (r2*r2*r)) * p * dt;
    vec3 prevP = p;
    float prevY = p.y;
    p += rd * dt;
    if(prevY * p.y < 0.0){
      float f = prevY / (prevY - p.y);
      vec3 cp = mix(prevP, p, f);
      float cr = length(cp.xz);
      if(cr > 2.6 && cr < 13.0){
        float ang = atan(cp.z, cp.x);
        float rings = 0.62 + 0.38*sin(cr*3.1 + 1.4*sin(cr*7.3 + 0.8));
        rings *= 0.80 + 0.20*sin(cr*11.7 + 2.1);
        float wisps = 0.82 + 0.18*sin(ang*3.0 - uTime*0.35 + cr*1.2);
        wisps *= 0.88 + 0.12*sin(ang*7.0 + uTime*0.22 - cr*2.0);
        float radial = pow(2.6/cr, 1.7);
        float edge = smoothstep(2.6, 3.2, cr) * smoothstep(13.0, 8.0, cr);
        vec3 vdir = normalize(vec3(-cp.z, 0.0, cp.x));
        float dop = 1.0 + 1.35*dot(vdir, -normalize(rd));
        dop = clamp(dop, 0.28, 2.4);
        float b = radial * rings * wisps * edge * dop * dop;
        vec3 dcol = mix(vec3(1.0,0.50,0.16), vec3(1.0,0.82,0.55), clamp(radial*1.1, 0.0, 1.0));
        dcol = mix(dcol, vec3(1.0,0.96,0.88), clamp((b-1.1)*0.5, 0.0, 0.55));
        col += dcol * b * 1.7 * trans;
        trans *= 0.30;
      }
    }
  }
  if(!captured){
    col += stars(normalize(rd)) * trans;
    float mr = sqrt(minR2);
    col += vec3(1.0,0.83,0.62) * exp(-abs(mr-1.5)*3.0) * 0.30;
  }
  col = 1.0 - exp(-col*1.15);
  col = pow(col, vec3(0.4545));
  gl_FragColor = vec4(col, 1.0);
}
```
